# Task 1 - Java Application (Spring Boot) with MongoDB Integration via REST API
### This task is a Spring Boot(Backend)-based REST API application integrated with MongoDB.  
### It allows users to create, retrieve, update, delete, and execute "Task" objects stored in a MongoDB database.

Each task contains details like ID, name, owner, and command.  
Commands are validated for safety and stored with their execution details.

The project demonstrates:
- Use of Spring Boot for backend development
- REST API creation using Spring annotations
- MongoDB integration with Spring Data
- API testing using Postman

# Tools and Technologies Used
- **Java 21**
- **Spring Boot**
- **Maven**
- **MongoDB**
- **Postman** (for API testing)
- **IntelliJ IDEA** 
- **Git & GitHub** (for version control)

# Task Setup
1. Open [Spring Initializr](https://start.spring.io/)
2. Select:
   - Project: Maven
   - Language: Java
   - Spring Boot: 3.x.x
   - Dependencies: Spring Web, Spring Data MongoDB
3. Download the generated ZIP file
4. Extract and open it in IntelliJ IDEA
5. Ensure MongoDB is installed and running locally
6. Configure MongoDB in `application.properties`:

# Folder Structure
<img width="664" height="327" alt="image" src="https://github.com/user-attachments/assets/e8ac743f-7171-4a93-ae04-312914374646" />

# Spring Annoations Used
- **@RestController** – defines a class that handles REST API requests.
- **@RequestMapping** – maps URL paths to specific controller methods.
- **@Autowired** – automatically injects required dependencies.
- **@Document** – maps a class to a MongoDB collection.
- **@Id** – marks a field as the primary key in MongoDB.

# Functionalities Implemented (REST api)
## 1. GET 
- Returns all tasks.
- If an id parameter is provided, returns the task with that ID.
- Returns 404 if not found.

## 2. PUT 
- Adds a new task.
- Validates the command (Does not allow commands that are unsafe like rm, shutdown, etc.)

Example input:

{
  "id": "123",
  "name": "Print Hello",
  "owner": "John Smith",
  "command": "cmd /c echo Hello World!"
}

## 3. DELETE 
- Deletes a task by ID.

##  4. PUT 
- Executes the command associated with the task.
- Stores the result and timestamp in the taskExecutions list.
- Returns the execution output.

## Screenshots:
## 1.Spring Initializr Setup
![Spring-initializr](https://github.com/user-attachments/assets/b312d59f-8103-46f8-a489-547710cad95c)
<br> 
<br>
![Spring-init-2](https://github.com/user-attachments/assets/69c17a3e-14f0-4a49-9abd-fef0942ea7e2)
<br>
<br>
## Running instance of Spring Boot
![Spring-boot-1](https://github.com/user-attachments/assets/51397330-033a-4545-bbff-fadc4fe9732c)


## GET All Tasks using http://localhost:8080/api/tasks
![Get-tasks](https://github.com/user-attachments/assets/64e4d64b-af09-4876-ab0a-e36fab5f6809)
<br>
### GET Task by ID using http://localhost:8080/api/tasks?id=124
![Get-id](https://github.com/user-attachments/assets/094ff948-971c-43e7-86a2-3718413c003c)
<br>
## GET Task by Name using http://localhost:8080/api/tasks/search?name=Print Hello
![Get-by-name](https://github.com/user-attachments/assets/062141d3-b1d7-4c14-85be-abdbd5cdf8e5)


## Creating Task using PUT http://localhost:8080/api/tasks
![Put-request](https://github.com/user-attachments/assets/91fd603b-5e74-4abe-9085-ffe10a2642cb)


## Execution of the Command and its Output http://localhost:8080/api/tasks/run/124
![Execution-of-cmd](https://github.com/user-attachments/assets/5b6cd22b-2a1b-4921-a214-c0997f50b725)

## DELETE Task by ID http://localhost:8080/api/tasks/123
![Delete](https://github.com/user-attachments/assets/fc8f132f-4f52-4145-8b6a-d6f5e3b5607f)

## Validation of Unsafe Commands
![Get-unsafe-command](https://github.com/user-attachments/assets/187f75c0-058d-42fe-894b-2d1f2c2c0c38)

## Task not found when id not present using get method
![Task-not-found](https://github.com/user-attachments/assets/eaf8b92a-40b5-4837-b8bb-d54146fcff40)

## Data Stored in MongoDB
![Mongo](https://github.com/user-attachments/assets/1bd62d0b-6098-4431-a31b-640beefd3c58)












