Here, you can find all relevant technical documentation for the HASKI Backend.

***

# Table of contents
* [API Endpoints](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#api-endpoints)
* [Service Functions](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#service-functions)
* [Abbreviations](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#abbreviations)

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

***

## Service Functions
The service layer contains all relevant services, that work as a central controller for the system. The service layer consists only of functions, there is no class they belong to. Here is a list of the functions and its purpose:
| Service Function | Input Parameter | Return Value | Explanation |
| ------ | ------ | ------ | ------ |
| add_course_creator_to_course | uow, created_by, created_at, course_id | dict of class course_creator_course | This function adds a course creator to a course. |
| add_student_to_course | uow, student_id, course_id | dict of class student_course | This function adds a student to a course. |
| add_student_to_learning_element | uow, student_id, topic_id | -/- | This function adds a student to all learning elements within a topic. |
| add_student_to_topics | uow, student_id, course_id | -/- | This function adds a student to all topics within a course. |
| add_student_learning_element_visit | uow, student_id, learning_element_id, visit_start | dict of class student_learning_element_visit | This function adds an entry to the DB, when a student visits a learning element. |
| add_student_topic_visit | uow, student_id, topic_id, visit_start, previous_topic_visit | dict of class student_topic_visit | This function adds an entry to the DB, when a student visits a topic. |
| add_teacher_to_course | uow, teacher_id, course_id | dict of class teacher_course | This function adds a teacher to a course. |
| create_admin | uow, user | dict of class admin | This functions creates a admin user. |
| create_course | uow, lms_id, name, university, created_by, created_at | dict of class course | This function adds a course to the system. |
| create_course_creator | uow, user | dict of class course_creator | This function creates a course creator user. |
| create_course_topic | uow, course_id, topic_id | dict of class course_topic | This function adds a course-topic-connection to the DB. |
| create_ils_input_answers | uow, questionnaire_id, answers | dict of class ils_input_answers | This function adds the answers to the ILS input dimension to the DB. |
| create_ils_perception_answers | uow, questionnaire_id, answers | dict of class ils_perception_answers | This function adds the answers to the ILS perception dimension to the DB. |
| create_ils_processing_answers | uow, questionnaire_id, answers | dict of class ils_processing_answers | This function adds the answers to the ILS processing dimension to the DB. |
| create_ils_understanding_answers | uow, questionnaire_id, answers | dict of class ils_understanding_answers | This function adds the answers to the ILS understanding dimension to the DB. |
| create_knowledge | uow, characteristic_id | dict of class knowledge | This function adds an entry for the knowledge characteristic to the DB. |
| create_learning_analytics | uow, characteristic_id | dict of class learning analytics | This function adds an entry for the learning analytics characteristic to the DB. |
| create_learning_characteristics | uow, student_id | dict of class learning characteristics | This function adds an entry for the learning characteristics to the DB. |
| create_learning_element | uow, topic_id, lms_id, activity_type, classification, name, created_by, created_at, university | dict of class learning_element | This function creates a new learning element. |
| create_learning_path | uow, user_id, lms_user_id, student_id, course_id, topic_id, algorithm | dict of class learning_path | This function creates a new learning path for a student in a topic. |
| create_learning_strategy | uow, characteristic_id | dict of class learning_strategy | This function adds an entry for the learning strategy characteristic to the DB. |
| create_learning_style | uow, characteristic_id | dict of class learning_style | This function adds an entry for the learning style characteristic to the DB. |
| create_list_k| uow, questionnaire_id, answers | dict of class list_k | This function adds the answers to the LIST K to the DB. |
| create_questionnaire | uow, student_id, ils_answers, list_k_answers | dict of class questionnaire | This function creates a questionnaire entry to the DB. |
| create_settings | uow, user_id | dict of class settings | This function adds the settings for a user. |
| create_student | uow, user | dict of class student | This function adds a student user. |
| create_teacher | uow, user | dict of class teacher | This function adds a teacher user. |
| create_topic | uow, course_id, lms_id, is_topic_id, parent_id, contains_le, name, university, created_by, created_at | dict of class topic | This function adds a topic to the system. |
| create_topic_learning_element | uow, topic_id, learning_element_id | dict of class topic_learning_element | This function adds a topic-learning-element-connection to the DB. |
| create_user | uow, name, university, lms_user_id, role | dict of class user | This function adds a user to the system. |
| delete_admin | uow, user_id | empty dict | This function deletes an admin user. |
| delete_course | uow, course_id | empty dict | This function deletes a  course. |
| delete_course_creator | uow, user_id | empty dict | This function deletes a course creator. |
| delete_course_creator_course | uow, course_id | empty dict | This function deletes the course creator from a course. |
| delete_course_topic_by_course | uow, course_id | empty dict | This function deletes all topics belonging to a course based on the course id. |
| delete_course_topic_by_topic | uow, topic_id | empty dict | This function deletes all topics belonging to a course based on the topic id. |
| delete_ils_input_answers | uow, questionnaire_id | empty dict | This function deletes the ils input dimension answers from the DB. |
| delete_ils_perception_answers | uow, questionnaire_id | empty dict | This function deletes the ils perceptiondimension answers from the DB. |
| delete_ils_processing_answers | uow, questionnaire_id | empty dict | This function deletes the ils processing dimension answers from the DB. |
| delete_ils_understanding_answers | uow, questionnaire_id | empty dict | This function deletes the ils understanding dimension answers from the DB. |
| delete_learning_element | uow, course_id, topic_id, learning_element_id | empty dict | This function deletes a learning element from the system. |
| delete_learning_path | uow, learning_path_id | empty dict | This function deletes a learning path from the system. |
| delete_learning_paths | uow, student_id | empty dict | This function deletes all learning paths for a student. |
| delete_learning_path_learning_element | uow, learning_path_id | empty dict | This function deletes the entries for the learning elements within a learning path. |
| delete_learning_path_topic | uow, learning_path_id | empty dict | This function deletes the entries for the topics within a leanring path. |
| delete_list_k | uow, questionnaire_id | empty dict | This function deletes the LIST-K answers from the DB. |
| delete_questionnaire | uow, questionnaire_id | empty dict | This function deletes the questionnaire for a student. |
| delete_settings | uow, user_id | empty dict | This function deletes the settings for a user. |
| delete_student | uow, user_id | empty dict | This function deletes a student user. |
| delete_teacher | uow, user_id | empty dict | This function deletes a teacher user. |
| delete_teacher_course | uow, teacher_id | empty dict | This function removes a teacher from a course. |
| delete_user | uow, user_id, lms_user_id | empty dict | This function deletes a user from the system. |
| delete_knowledge | uow, characteristic_id | empty dict | This function deletes the knowledge characteristic of a student. |
| delete_learning_analytics | uow, characteristic_id | empty dict | This function deletes the learning analytics characteristic of a student. |
| delete_learning_characteristics | uow, student_id | empty dict | This function deletes the learning characteristics of a student. |
| delete_learning_strategy | uow, characteristic_id  | empty dict | This function deletes the learning strategy of a student. |
| delete_learning_style | uow, characteristic_id  | empty dict | This function deletes the learning style of a student. |
| delete_student_course | uow, student_id | empty dict | This function removes a student from a course. |
| delete_student_learning_element | uow, student_id | empty dict | This function deletes the student-learning-element-connection. |
| delete_student_learning_element_visit | uow, student_id | empty dict | This function removes all visits of a learning element for a student. |
| delete_student_topic | uow, student_id | empty dict | This function deletes the student-topic-connection. |
| delete_student_topic_visit | uow, student_id | empty dict | This function removes all visits of a topic for a student. |
| delete_topic | uow, topic_id | empty dict | This function deletes a topic from the system. |
| delete_topic_learning_element_by_topic | uow, topic_id | empty dict | This function removes the topic-learning-element-connection based on the topic id. |
| delete_topic_learning_element_by_learning_element | uow, learning_element_id | empty dict | This function removes the topic-learning-element-connection based on the learning elementid. |


***

## Abbreviations

* lms: Learning Management System
* uow: Unit of Work