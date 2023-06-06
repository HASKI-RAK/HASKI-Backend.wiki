Here, you can find all relevant technical documentation for the HASKI Backend.

***

# Table of contents
* [Abbreviations](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#abbreviations)
* [API Endpoints](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#api-endpoints)
* [Database](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#database)
* [Domain Layer](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#domain-layer)
    * [Domain Model](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#domain-model)
    * [Learners Model](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#learners-model)
    * [Tutoring Model](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#tutoring-model)
    * [User Administration](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#user-administration)
* [Repository](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#repository)
* [Service Functions](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#service-functions)
* [Unit of Work](https://github.com/HASKI-RAK/HASKI-Backend/wiki/Technical-Documentation#unit-of-work)

***

## Abbreviations

* lms: Learning Management System
* uow: Unit of Work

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

## Database

![HASKI_DB_Schema_Farbe](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/a08b259e-e500-402e-8f4e-71d6d6cd7016)

***

## Domain Layer

Here, you can find all relevant information about the models within the domain layer.

### Domain Model
The main goal of the Domain Model is the administration of the learning elements and the course structure. It should help with managing the needed metadata and providing the learning elements.

![Domain_Model_Class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/430642c6-0797-4046-b727-15044ae49df9)

***

### Learners Model
The Learners Model is mainly for analysing the students and representing their learning characteristics. 

![Learners_Model_Class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/8e32bafd-72d4-4837-94fd-868a7b562469)

***

### Tutoring Model
The Tutoring Model is the central recommendation engine, that creates the learning paths based on the students data.

![Tutoring_Model_class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/aba6b1c8-c046-4a28-8238-64b527897f6c)

***

###  User Administration
The User Administration is mainly focusing on managing the Users and their settings.

![User_Administration_Class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/734194db-714e-4f7a-90cf-6f40bc9536f4)


***

### Repository

The Repositroy provides the functions to manipulate the data in the database. It is based on two classes: An AbstractRepository and the SqlAlchemyRepository. The abstract methods in the Abstract class are implemented in the SqlAlchemyRepository.

![Repository_Class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/ad085697-d113-45c8-818f-a5546176cb3b)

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
| get_course_by_id | uow, user_id, lms_user_id, course_id | dict of class course | This function returns the data for a specific course. |
| get_courses_by_student_id | uow, user_id, lms_user_id, student_id | dict of class course | This function returns a list of all courses a student is in. |
| get_courses_for_teacher | uow, user_id, teacher_id | dict of class course | This function returns a list of courses for a teacher. |
| get_course_topic_by_course | uow, course_id | dict of class course_topic | This function returns all topics for a specific course based on the course id. |
| get_course_topic_by_topic| uow, topic_id | dict of class course_topic | This function returns all topics for a specific course based on the topic id. |
| get_knowledge | uow, characteristic_id | dict of class knowledge | This function returns the knowledge dimension of a student. |
| get_knowledge_by_student_id | uow, student_id | dict of class knowledge | This function returns the knowledge dimension of a student based on the student id. |
| get_learning_analytics | uow, characteristic_id | dict of class learning_analytics | This function returns the learning analytics dimension of a student. |
| get_learning_analytics_by_student_id | uow, student_id | dict of class learning_analytics | This function returns the learning analytics dimension of a student based on the student id. |
| get_learning_characteristics | uow, student_id, user_id, lms_user_id | dict of class learning_characteristics | This function returns the learning characteristics of a student. |
| get_learning_element_by_id | uow, user_id, lms_user_id, student_id, course_id, topic_id, learning_element_id | dict of class learning_element | This function returns the details about a learning element. |
| get_learning_elements_for_course_id | uow, user_id, lms_user_id, student_id, course_id | dict of class learning_element | This function returns a list of learning elements within a course. |
| get_learning_elements_for_course_and_topic_id | uow, user_id, lms_user_id, student_id, course_id, topic_id | dict of class learning_element | This function returns a list of learning elements within a course and for a specific topic. |
| get_learning_elements_for_topic_id | uow, topic_id | dict of class learning element | This function returns a list of learning elements within a specific topic. |
| get_learning_element_recommendation | uow, user_id, lms_user_id, student_id, course_id, topic_id | dict of class learning element | This function returns the learning element within a topic, that is the next recommended for a user (next in path that is not yet done). |
| get_learning_path | uow, user_id, lms_user_id, student_id, course_id, topic_id | dict of class learning_path | This function returns the saved learning path of a student from the DB. |
| get_learning_paths | uow, student_id | dict of class learning path | This function returns a list of all learning paths for a student. |
| get_learning_strategy | uow, characteristic_id | dict of class learning_strategy | This funtion returns the learning strategy dimension for a student. |
| get_learning_strategy_by_student_id | uow, student_id | dict of class learning_strategy | This function returns the learning strategy dimension for a student based on the student id. |
| get_learning_style | uow, characteristic_id | dict of class learning_style | This function returns the learning style dimension for a student. |
| get_learning_style_by_student_id | uow, student_id | dict of class learning_style | This function returns the learning style dimension for a student based on the student id. |
| get_sub_topic_by_topic_id | uow, user_id, lms_user_id, student_id, course_id, topic_id | dict of class topic | This function returns a list of all sub-topics for a specific topic. |
| get_topic_by_id | uow, user_id, lms_user_id, course_id, student_id, topic_id | dict of class topic | This function returns the detailed information for a topic. |
| get_topics_by_student_and_course_id | uow, user_id, lms_user_id, student_id, course_id | dict of class topic | This function returns a list of topics within a course and infos for a student. |
| get_topics_for_course_id | uow, course_id | dict of class topic | This function returns a list of topics for a course. |
| get_topic_learning_element_by_topic | uow, topic_id | dict of topic_learning_element | This function returns a list of topic and learning element connections by the topic id. |
| get_topic_learning_element_by_learning_element | uow, learning_element_id | dict of topic_learning_element | This function returns a list of topic and learning element connections by the learning element id. |
| get_users_by_admin | uow, user_id, lms_user_id | dict of class user | This function returns a list of all users for the same university as the admin is in. |
| get_settings_for_user | uow, user_id | dict of class settings | This function returns the settings for a user. |
| get_user_by_id | uow, user_id, lms_user_id | dict of class user | This function returns the details for a user. |
| reset_knowledge | uow, user_id, lms_user_id, characteristic_id | dict of class knowledge | This function resets the knowledge dimension for a student to its default values based on the characteristic id. |
| reset_knowledge_by_student_id | uow, user_id, lms_user_id, student_id | dict of class knowledge | This function resets the knowledge dimension for a student to its default value based on the student id. |
| reset_learning_analytics | uow, user_id, lms_user_id, characteristic_id | dict of class learning_analytics | This function resets the learning analytics dimension for a student to its default values based on the characteristic id. |
| reset_learning_analytics_by_student_id | uow, user_id, lms_user_id, student_id | dict of class learning_analytics | This function resets the learning analytics dimension for a student to its default values based on the student id. |
| reset_learning_characteristics | uow, user_id, lms_user_id, student_id | dict of class leanring_charcteristic | This function resets all learning characteristic dimensions for a student to its default value. |
| reset_learning_strategy | uow, user_id, lms_user_id, characteristic_id | dict of class learning_strategy | This function resets the learning strategy dimension of a student to its default values based on the characteristic id. |
| reset_learning_strategy_by_student_id | uow, user_id, lms_user_id, student_id | dict of class learning_strategy | This function resets the learning strategy dimension of a student to its default values based on the student id. |
| reset_learning_style | uow, user_id, lms_user_id, characteristic_id | dict of class learning style | This function resets the learning style dimension of a student to its default values based on the characteristic id. |
| reset_learning_style_by_student_id | uow, user_id, lms_user_id, student_id | dict of class learning style | This function resets the learning style dimension of a student to its default values based on the student id. |
| reset_settings | uow, user_id | dict of class settings | This function resets the settings of a user to its default values. |
| update_course | uow, course_id, lms_id, name, university | dict of class course | This function updates the detailed information about a course. |
| update_learning_element | uow, learning_element_id, lms_id, activity_type, classification, name, created_by, created_at, last_updated, university | dict of class learning_element | This function updates the detailed information about a learning element. |
| update_learning_style_by_student_id | uow, user_id, lms_user_id, student_id, perception_dimension, perception_value, input_dimension, input_value, processing_dimension, processing_value, understanding_dimension, understanding_value | dict of class learning style | This function updates the learning style of a student. |
| update_previous_learning_element_visit | uow, student_id, visit_time | -/- | This function updates a student learning element visit with the visit end time (visit start time of the next element). |
| update_previous_topic_visit | uow, student_id, visit_time | -/- | This function updates a student topic visit with the visit end time (visit start time of the next topic). |
| update_settings_for_user | uow, user_id, theme, pswd | dict of class settings | This function updates the settings of a user. |
| update_student_learning_element | uow, student_id, learning_element_id, visit_time | -/- | This function adds a new visit to a learning element by a student. |
| update_topic | uow, topic_id, lms_id, is_topic, parent_id, contains_le, name, university, created_by, created_at, last_updated | dict of class topic | This function updates the detailed information about a topic. |
| update_user | uow, user_id, lms_user_id, name, university | dict of class user | This function updates the information about a user. |

***

## Unit of Work
The Uniot of Work is for managing the connection to the database.

![UoW_Class](https://github.com/HASKI-RAK/HASKI-Backend/assets/49634213/a439a005-1599-4eb5-97ad-af47b090cb26)

***

