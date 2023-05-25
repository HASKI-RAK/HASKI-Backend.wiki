Here, you can find all relevant technical documentation for the HASKI Backend.

***

# Table of contents
* [API Endpoints](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#api-endpoints)

***

## API Endpoints
The API Endpoints are created using REST. The OpenAPI Specification can be found [here](https://github.com/HASKI-RAK/HASKI-Backend/blob/main/entrypoints/HASKI-OAS.yaml). A list of Endpoints and their funconality is stated below:

| Endpoint | HTTP Methods | Explanaition | Prerequisite |
| ------ | ------ | ------ | ------ |
| /lms/user | POST | Create a new user in the HASKI System based on information available in the LMS | |
| /lms/user/<user_id>/<lms_user_id> | PUT, DELETE | Update or delete a user in the HASKI System | User exists |
| /user/<user_id>/<lms_user_id> | GET | Get all user information based on the ID of the user | User exists |
| /lms/course | POST | Create a new course in the HASKI System based on the LMS data | A course creator is created |
| /lms/course/<course_id>/<lms_course_id> | PUT, DELETE | Update or delete a course in the HASKI System | Course exists |
| /lms/course/<course_id>/<lms_course_id>/topic | POST | Create a new topic in the HASKI System for a course | Course exists |
| /lms/course/<course_id>/<lms_course_id>/topic/<topic_id>/<lms_topic_id> | PUT, DELETE | Update or delete a specific topic in the HASKI System | Topic exists |
| /lms/course/<course_id>/<lms_course_id>/topic/<topic_id>/<lms_topic_id>/learningElement | POST | Create a learning element in a topic in the HASKI System | Topic exists |
| /lms/course/<course_id>/<lms_course_id>/topic/<topic_id>/<lms_topic_id>/learningElement/<learning_element_id>/<lms_learning_element_id> | PUT, DELETE | Update or delete a specific learning element in the HASKI System | Learning element exists |
| /lms/course/<course_id>/student/<student_id> | POST | Add a student to a HASKI course | Course and student exist |
| /lms/course/<course_id>/teacher/<teacher_id> | POST | Add a teacher to a HASKI course | Course and teacher exist |
| /lms/student/<student_id>/<lms_user_id>/topic/<topic_id> | POST | Report a students visit in a topic | Student and topic exist, student is in course |
| /lms/student/<student_id>/<lms_user_id>/learningElement/<learning_element_id> | POST | Report a students visit of a learning element | Student and learning element exist, student is in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/learningElement | GET | Get a list of all available learning elements for a course for a student | Course and student exist |
| /user/<user_id>/<lms_user_id>/student/<student_id>/learningCharacteristics | GET, DELETE | Get or delete the learning characteristics of a student | Student exists |
| /lms/student/<student_id>/<lms_user_id>/questionnaire | POST | Submit the students answers to the ILS and LIST-K questionnaire | Student exists |
| /user/<user_id>/<lms_user_id>/student/<student_id>/learningStyle | GET, PUT, DELETE | Get, update or delete (reset to default) the data about the learning style of a student | Student exists |
| /user/<user_id>/<lms_user_id>/student/<student_id>/learningStrategy | GET, DELETE | Get or delete (reset to default) the data about the learning strategy of a student | Student exists |
| /user/<user_id>/<lms_user_id>/student/<student_id>/learningAnalytics| GET, DELETE | Get or delete (reset to default) the data about the learning analytics of a student | Student exists |
| /user/<user_id>/<lms_user_id>/student/<student_id>/knowledge| GET, DELETE | Get or delete (reset to default) the data about the knowledge of a student | Student exists |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course | GET | Get all courses a student is registered in | Student and course exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id> | GET | Get a specific course for a student | Student and course exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic | GET | Get all topics in a course for a student | Student and course exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id> | GET | Get a specific topic in a course for a student | Student and course exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id>/subtopic | GET | Get all subtopics for a topic in a course for a student | Student, course and topic exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id>/learningElement | GET | Get all learning elemnts for a topic in a course for a student | Student, course and topic exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id>/learningElement/<learning_element_id> | GET | Get a specific learning elemnt for a topic in a course for a student | Student, course and topic exist, Student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id>/recommendation | GET | Get the next recommended learning element within a topic for a student | Student, course and topic exist, student in course |
| /user/<user_id>/<lms_user_id>/student/<student_id>/course/<course_id>/topic/<topic_id>/learningPath | GET, POST | Get or create a learning path for a student for a topic | Student and topic exist, student in course |
| /user/<user_id>/<lms_user_id> | GET | Get a user by its user ID | User exists |
| /user/<user_id>/<lms_user_id>/settings | GET, PUT, DELETE | Get, update or delete (reset to default) users settings | User exists |
| /logs/frontend | POST | Post the frontend logs for storage | |
| /user/<user_id>/<lms_user_id>/admin/<admin_id>/user | GET | Get a list of all users as admin | Admin exists |
| /user/<user_id>/<lms_user_id>/admin/<admin_id>/logs | GET | Get all logs of the system as admin | Admin exists |
| /user/<user_id>/<lms_user_id>/teacher/<teacher_id>/course | GET | Get all courses for a teacher | Techer and courses exist, Teacher in course |