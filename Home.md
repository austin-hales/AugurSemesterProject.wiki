# Group 16 Sprint 1 Design Document

***

## Deployment Environment
[Deployment Environment](http://ec2-18-217-141-58.us-east-2.compute.amazonaws.com:3333/)

## Functional Requirements

***
1. Insert Project Information
* User shall be able to fill out form that provides newcomers with information about the project
* The system shall retrieve the provided information and insert the information into the database

2. View the Project Information
* User shall be able to search for GitHub projects
* If a user has previously provided information about the project, the system shall retrieve the information from the database
* The system shall display the information on the web page

3. Edit/ Update the Project Information
* System should retrieve the information previously provided
* User shall edit any part of the information and click save
* System shall then update the database

## Database Design

***
### ERD
[[https://github.com/austin-hales/AugurSemesterProject/blob/master/Images/ERD.png|alt=ERD Image]]
### DDL

`
ALTER TABLE projects DROP FOREIGN KEY fk_projects;<br>
ALTER TABLE projects DROP FOREIGN KEY fk_projects_1;<br>
ALTER TABLE projects DROP FOREIGN KEY fk_projects_2;<br>

DROP TABLE projects;<br>
DROP TABLE project_goals;<br>
DROP TABLE project_topics;<br>
DROP TABLE project_languages; <br>

CREATE TABLE projects (<br>
id int(11) NOT NULL,<br>
url varchar(255) NULL,<br>
owner_id int(11) NULL,<br>
name varchar(255) NULL,<br>
description varchar(255) NULL,<br>
language varchar(255) NULL,<br>
created_at timestamp NULL,<br>
forked_from int(11) NULL,<br>
deleted tinyint(1) NULL,<br>
updated_at timestamp NULL,<br>
PRIMARY KEY (id) <br>
);<br>
CREATE TABLE project_goals (<br>
project_id int(11) NOT NULL,<br>
goals varchar(255) NOT NULL,<br>
created_at timestamp NULL,<br>
PRIMARY KEY (project_id, goals) <br>
);<br>
CREATE TABLE project_topics (<br>
project_id int(11) NOT NULL,<br>
topic_name varchar(255) NOT NULL,<br>
created_at timestamp NULL,<br>
deleted tinyint(1) NULL,<br>
PRIMARY KEY (project_id, topic_name) <br>
);<br>
CREATE TABLE project_languages (<br>
project_id int(11) NULL,<br>
language varchar(255) NULL,<br>
bytes int(11) NULL,<br>
created_at timestamp NULL<br>
);<br>

ALTER TABLE projects ADD CONSTRAINT fk_projects FOREIGN KEY (id) REFERENCES project_languages (project_id) ON DELETE CASCADE ON UPDATE CASCADE;<br>
ALTER TABLE projects ADD CONSTRAINT fk_projects_1 FOREIGN KEY (id) REFERENCES project_topics (project_id) ON DELETE CASCADE ON UPDATE CASCADE;<br>
ALTER TABLE projects ADD CONSTRAINT fk_projects_2 FOREIGN KEY (id) REFERENCES project_goals (goals) ON DELETE CASCADE ON UPDATE CASCADE;<br>`

***

### User Interface Files
1. /frontend/app/components/NewForm.vue
2. /frontend/app/components/Tabs.vue
3. Third

### Model Files (Database Access)
1. /frontend/public/handleNewForm.py
2. /frontend/public/retrieveData.py
3. /frontend/public/updateForm.py

### Controller Files (API or other)
1. /frontend/app/router/router.js
2. Second
3. Third

## Languages used and skill gaps
### Languages
1. HTML
* Used to display the form and information that is retrieved from the information
2. Python
* Used to retrieve the information from the HTML form
* Used to connect to the database and then inserts the information to the database
3. SQL
* Used to create tables and to insert, update, or retrieve information
4. JavaScript
* Used to update the webpage when the user interacts with certain elements or buttons

### Skill Gaps
1. Getting HTML and Python to work together
2. Structure of Augur (frontend, backend, file structure)

