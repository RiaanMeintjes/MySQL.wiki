Scenario

A tech company wants to launch a Global Coding Bootcamp Platform. This platform allows learners from around the world to enroll in programming bootcamps, track their progress, complete coding assessments, download learning resources, and receive skill certificates.

You are hired as the Database Designer to develop a MySQL database for this platform.

System Requirements

1. Learner Accounts

    Each learner must register an account with:
        Unique username
        Password
        Account status (Active or Blocked)
        Subscription expiry date
        Maximum storage limit for resources
    When the subscription expires, the learner’s account must be blocked until renewal.

2. Mentors (Instructors)

    Each mentor has a profile:
        Name
        Email
        Specialization
    Mentors can teach multiple bootcamps.

3. Bootcamps (Courses)

    Each bootcamp must store:
        Title
        Category (e.g., Web, Data Science, Mobile)
        Level (Beginner, Intermediate, Advanced)
        Capacity limit (maximum number of learners)
        Assigned mentor
    Learners can enroll in multiple bootcamps.

4. Enrollments

    Track learner enrollments for each bootcamp.
    Prevent enrollment beyond capacity.
    Prevent duplicate enrollments for the same learner and bootcamp.

5. Modules & Progress

    Each bootcamp has multiple learning modules.
    For each learner in each module, track:
        Completion status (Not Started, In Progress, Completed)
        Progress percentage (0–100%)
        Skill points earned

6. Assessments & Results

    Each bootcamp contains assessments (quizzes, coding challenges, projects).
    For each learner, record:
        Marks obtained (0–100)
        Skill score gained

7. Digital Resources

    Resources available: PDFs, videos, slides, code samples.
    Track:
        Resource type
        Size (MB)
        Number of downloads
    Learners have limited storage.

8. Error Logging

    Log system errors, such as:
        Login failures
        Submission errors
        Payment or subscription failures
    Each error record stores:
        Learner ID (if applicable)
        Error category
        Error message
        Timestamp

[01_create_database.sql](https://github.com/user-attachments/files/26165274/01_create_database.sql)
[02_insert_data.sql](https://github.com/user-attachments/files/26165275/02_insert_data.sql)
[03_views.sql](https://github.com/user-attachments/files/26165267/03_views.sql)
[04_stored_procedures.sql](https://github.com/user-attachments/files/26165268/04_stored_procedures.sql)
[05_triggers.sql](https://github.com/user-attachments/files/26165269/05_triggers.sql)
[06_indexes.sql](https://github.com/user-attachments/files/26165270/06_indexes.sql)
[ER Diagram.pdf](https://github.com/user-attachments/files/26165271/ER.Diagram.pdf)
[global_bootcamp_backup.sql](https://github.com/user-attachments/files/26165272/global_bootcamp_backup.sql)
[User_documentation.pdf](https://github.com/user-attachments/files/26165273/User_documentation.pdf)