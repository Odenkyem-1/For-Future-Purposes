# UMaT Course Recommender — README and Technical Report

## Overview
UMaT Course Recommender is a PHP/MySQL web application that recommends next-semester courses for students based on program requirements, academic progress, prerequisites, student preferences, peer trends, and instructor quality. It also supports saving selections, registering courses, and learning from student feedback.

This document explains:
- How recommendations are generated and on what basis
- System architecture and data flow
- How to install, set up, and use the system
- Configuration, customization, and troubleshooting tips


### Key Features
- Personalized course recommendations per student and semester
- Multi-factor scoring: program requirements, prerequisites, career interests, learning style, peer popularity, past performance, instructor ratings
- Credit load optimization with configurable buffer
- Save and register recommended courses
- Feedback capture and adaptive tuning


## How Recommendations Are Generated
The recommendation pipeline is implemented in backend/utilities/RuleEngine.php and orchestrated by backend/controllers/RecommendationController.php.

1) Gather inputs
- Student profile: program_id, semester_enrolled, is_full_time, career_interest, learning_style_pref, current_cwa, max_credits_per_semester (StudentModel::getStudentById)
- Completed courses with grades and credits (StudentModel::getCompletedCourses)
- Program requirements (CourseModel::getProgramRequirements)
- Available courses for target semester/year (CourseModel::getAvailableCourses)
- Course prerequisites (CourseModel::getAllPrerequisites)
- Peer popularity among students in the same program (CourseModel::getPopularCourses)
- Instructor ratings (sql/augment_recommendation_extensions.sql -> instructor_ratings)

2) Filter out previously-taken courses
- Remove any course whose course_code exists in the student’s completed courses list.

3) Score each available course (0..1)
For each candidate course, RuleEngine::calculateCourseScore computes a weighted score from these normalized factors:
- Program requirement (28%): 1.0 if core requirement; 0.8 if program elective; else 0
- Prerequisite fulfillment (25%): 1.0 if all prereqs met; 0 if any missing; 0.5 if taken but below min grade
- Career alignment (16%): simple keyword match of student’s career_interest against course title/department; 0.8 on match; else 0
- Learning style match (12%): exact match 1.0; balanced 0.7; weak match 0.3; neutral 0.5 when no preference
- Peer popularity (7%): derived from most popular courses in the program; top ranks receive higher scores (down by ~0.2 per rank)
- Past performance in related area (7%): weighted average grade on courses in the same department mapped to 0..1 (≥80→1.0, 70–79→0.85, 60–69→0.7, 50–59→0.5, <50→0.3)
- Instructor quality (5%): average rating (1–5) mapped to 0..1; neutral 0.5 when no data

4) Adjust for academic standing (CWA)
- The total score is multiplied by a CWA adjustment:
  - ≥75: x1.2, 60–74: x1.0, 50–59: x0.8, <50: x0.6

5) Priority assignment
- Priority 1 for program requirements with all prerequisites met
- Otherwise, priority derived from closeness of course level to the student’s expected level for the next semester (on‑level → 2, below → 3, above → 4)

6) Sort and enforce credit policy
- Sort primarily by confidence_score (desc), then by priority (asc)
- Apply credit constraints (RuleEngine::applyCreditConstraints):
  - targetCredits = max(12, maxCreditsPerSemester − creditLoadBuffer)
  - Add courses in order until targetCredits, optionally filling up to maxCredits without exceeding it
- Limit the final list to maxRecommendations (default 10)

7) Explanations and details
- Each recommendation includes course details, confidence_score, priority, and human‑readable reasons (e.g., “Program requirement”, “Matches learning style”).


### Basis and Data Sources
- Academic performance: students.current_cwa and per‑course grades (student_courses.cwa_grade). The system recalculates and persists current_cwa after course completion.
- Program requirements: program_requirements joined with courses
- Prerequisites: prerequisites with optional min_grade per prerequisite
- Credit load: students.max_credits_per_semester with a configurable buffer
- Student preferences: students.career_interest, students.learning_style_pref
- External factors:
  - Peer popularity: derived from student_courses of students in the same program
  - Instructor quality: instructor_ratings (see sql/augment_recommendation_extensions.sql)


## System Architecture and Data Flow
- Controller: backend/controllers/RecommendationController.php
  - Endpoints for getting, saving, registering, and updating recommendations
  - Determines next semester and target academic year
- Rule Engine: backend/utilities/RuleEngine.php
  - Applies the scoring logic and credit constraints
- Models:
  - backend/models/StudentModel.php (student profile, completions, preferences, CWA calculation, moving registered → completed)
  - backend/models/CourseModel.php (program requirements, availability, prerequisites, popularity)
- Frontend: frontend/views/dashboard/recommendations.php
  - Renders recommendations and calls controller endpoints to save/register


## Installation and Setup
Prerequisites
- PHP 8+ with mysqli, a web server (XAMPP recommended), and MySQL/MariaDB
- Clone this repository into your web root (e.g., c:\xampp\htdocs\course-recommender)

1) Configure the database
- Edit backend/config/db_connection.php with your DB host/user/password and database name

2) Create and seed the database
- Create database: umat_course_recommender
- Run the schema/data SQL files in /sql as needed:
  - sql/DSS_Pro_1.sql (base schema/data, if present in your environment)
  - sql/add_more_courses_semesters.sql
  - sql/sample_course_availability.sql
  - sql/sample_student_courses.sql
  - sql/augment_recommendation_extensions.sql (adds instructor_ratings, schedule, time constraints)
- Optional helper: open run_sql_files.php in a browser to execute a subset of seed files and verify data

3) Add a test student (optional)
- Open add_test_student.php in a browser to insert a sample student (STD001) and some completed courses
- Use quick_login.php to start a session as STD001 for quick testing

4) Launch
- Navigate to frontend/views/dashboard/recommendations.php (or the dashboard) while logged in


## Using the System (End‑Users)
- Visit the Recommendations page in the dashboard
- Choose a target semester from the dropdown
- Review each recommended course’s score and reasons
- Select courses and click “Save Selected” or “Register Selected”
  - Save stores preferences for later
  - Register inserts into registered_courses and logs feedback as accepted
- Return to “Saved Courses” to review selections


## API Endpoints (Controller actions)
Base: backend/controllers/RecommendationController.php
- GET ?action=get_recommendations[&semester=N]
  - Returns an array of {course_code, course_title, credits, confidence_score, priority, reasons}
- GET ?action=get_updated_recommendations
  - Re-scores recommendations using past feedback adjustments
- POST ?action=save_recommendations
  - Body JSON: { course_codes: string[], recommendation_type: "saved" }
- POST ?action=register_courses
  - Body JSON: { course_codes: string[] }


## Persistence, CWA, and Feedback
- Registering courses writes to registered_courses; upon completion, StudentModel::completeRegisteredCourses moves them to student_courses and recalculates students.current_cwa, keeping the student table in sync.
- All actions on recommendations can be logged into recommendation_feedback and used to adjust future scores.


## Configuration and Tuning
Open backend/utilities/RuleEngine.php to adjust:
- weights: factor weights
- minConfidenceScore: threshold to include a course
- maxRecommendations: cap per request
- creditLoadBuffer: how many credits under max to aim for before optionally filling


## Troubleshooting
- “Database connection failed”: verify backend/config/db_connection.php credentials and that MySQL is running
- “No recommendations available”: ensure course_availability has rows for the requested semester/year and that the student has a program and some completed courses
- Prerequisite issues: confirm prerequisites table entries and student_courses grades are present
- Instructor quality always neutral: run sql/augment_recommendation_extensions.sql to seed instructor_ratings


## Extensibility Roadmap
- Time‑table conflict avoidance using course_schedule and student_time_constraints
- Smarter career alignment (NLP/embedding matching against course descriptions)
- Collaborative filtering based on similar students’ selections
- Admin UI for tuning weights and reviewing feedback analytics


Credits: Built with PHP and MySQL. See source paths in this repo for implementation details.

## Database Schema and SQL Assets Report

This project uses a single MySQL database named `umat_course_recommender`. The primary schema and seed data live in sql/DSS_Pro_1.sql, with additional data and extensions in the other SQL files.

### Core schema (from sql/DSS_Pro_1.sql)

- faculties
  - faculty_id (PK), faculty_name, campus
- programs
  - program_id (PK), program_name, faculty_id (FK→faculties), degree_type, duration_years, is_feepaying, total_credits_required
- courses
  - course_code (PK), course_title, credits (1–4), course_type, learning_style, level (100–500), department, is_project, has_lab
- prerequisites
  - (course_code, prerequisite_code) (PK), min_grade; both FK→courses
- program_requirements
  - (program_id, course_code) (PK), is_core, recommended_semester; FK→programs, FK→courses
- students
  - student_id (PK), first_name, last_name, program_id (FK→programs), current_cwa (0–100), semester_enrolled, is_full_time, max_credits_per_semester (default 18), career_interest, learning_style_pref, profile_image
- student_courses (completed courses)
  - (student_id, course_code) (PK), semester_taken, cwa_grade (0–100), instructor_rating (1–5); FK→students, FK→courses
- course_availability
  - (course_code, academic_year, semester) (PK), instructor_id, available_slots; FK→courses
- student_recommendations
  - id (PK AI), student_id (FK→students), course_code (FK→courses), recommendation_type, priority, confidence_score, created_at; index(student_id, recommendation_type)
- registered_courses
  - registration_id (PK AI), student_id (FK→students), course_code (FK→courses), academic_year, semester, registration_date, is_printed
- recommendation_feedback
  - id (PK AI), student_id (FK→students), course_code (FK→courses), action ENUM('accepted','rejected'), feedback, created_at; index(student_id, course_code)


Notes and constraints
- Credits and grade fields have explicit range checks where defined
- Levels are 100–500; semesters are 1–8; academic_year is 'YYYY/YYYY'
- program_requirements and prerequisites drive eligibility and priority
- student_courses is the canonical source for completed courses and grades (used to compute CWA and peer popularity)

### Extensions (from sql/augment_recommendation_extensions.sql)

- instructor_ratings
  - id (PK AI), instructor_id, rating (1–5), rated_at; index(instructor_id)
  - Used by RuleEngine::scoreInstructorQuality
- course_schedule
  - id (PK AI), course_code (FK→courses), day_of_week, start_time, end_time, location; composite index
  - Intended for timetable conflict checks (future work)
- student_time_constraints
  - id (PK AI), student_id (FK→students), day_of_week, start_time, end_time, reason; composite index
  - Intended to respect personal time constraints (future work)
- vw_instructor_quality view summarizes average ratings per instructor

### Seed and enrichment files

- sql/add_more_courses_semesters.sql
  - Adds a comprehensive CSE track: CSE 111..427 across semesters; maps availability for AY 2023/2024; maps many to program_requirements for BSc-CSE
- sql/complete_courses_sem1_to_8.sql
  - Adds foundational Math/Science/Engineering courses; fills out CS/EE/ME curricula over all 8 semesters, with availability and program_requirements; expands prerequisites for proper sequencing
- sql/sample_course_availability.sql
  - Adds a smaller set of availability rows for testing sem 1–4 and ensures required courses exist in courses; adds prerequisites for these
- sql/sample_student_courses.sql
  - Seeds completed courses with grades and instructor_rating for STD001 and several sample students across programs
- sql/DSS_Pro_1.sql
  - Creates the database and core schema, inserts faculties/programs, populates many baseline courses, program_requirements (multiple faculties), prerequisites, and detailed course_availability for AY 2023/2024 (semesters 1–8). Also inserts multiple sample students with diverse profiles.

### How the schema supports the recommendation logic

- Program requirements: program_requirements joined with courses feeds the program_requirement factor and priority determination
- Prerequisites: prerequisites table enforces eligibility and the prerequisite_fulfillment score (including min_grade)
- Availability: course_availability limits candidates to the requested semester and academic year; also supplies instructor_id used for instructor quality
- Student profile and preferences: students provides program_id, current_cwa, semester_enrolled, max_credits_per_semester, career_interest, learning_style_pref used by RuleEngine
- Academic performance and peer signals: student_courses provides grades (for past performance by department) and population signals for peer_popularity queries
- External quality: instructor_ratings feeds instructor quality scoring; vw_instructor_quality can be used for aggregation
- Feedback loop: recommendation_feedback logs accepted/rejected choices and optional comments; student_recommendations stores saved/generated picks for history and analytics

### Typical data flow and updates

- After a registration, registered_courses is written; on completion, StudentModel::completeRegisteredCourses moves rows to student_courses with grades and recalculates students.current_cwa
- The rule engine then reads fresh CWA and completions for the next cycle

### Setup sequence (recommended)

1) Run sql/DSS_Pro_1.sql to create the database, schema, and initial data
2) Run sql/complete_courses_sem1_to_8.sql to expand curricula, availability, and prerequisites
3) Optionally run sql/add_more_courses_semesters.sql for deeper CSE coverage
4) Run sql/augment_recommendation_extensions.sql to add instructor_ratings and time-constraint structures
5) Seed sample completions via sql/sample_student_courses.sql (or use add_test_student.php)

### Observed consistency with application code

- Controller and RuleEngine assume AY '2023/2024' when an explicit semester is requested, which aligns with the seed data across all SQLs
- All tables referenced by the backend exist in the schema above; instructor_ratings is optional but recommended for better scoring
