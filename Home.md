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
### DDL
`
ALTER TABLE `projects` DROP FOREIGN KEY `fk_projects`;
ALTER TABLE `projects` DROP FOREIGN KEY `fk_projects_1`;
ALTER TABLE `projects` DROP FOREIGN KEY `fk_projects_2`;
`

***

### User Interface Files
1. First one
2. Second
3. Third

### Model Files (Database Access)
1. First
2. Second
3. Third

### Controller Files (API or other)
1. First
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

