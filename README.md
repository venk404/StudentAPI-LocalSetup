
# Student Management API

This project is a simple Student Management API built using FastAPI. It allows for basic CRUD operations on student data. The API supports creating, reading, updating, and deleting student information.



## Features

- Create Student: Add a new student.
- Get All Students: Retrieve a list of all students.
- Get Student by ID: Retrieve a specific student by their ID.
- Update Student: Update a student's information.
- Delete Student: Delete a student by their ID.


## Requirments
- Python 3.11+
- PIP
- Docker & Docker Compose
- Make

## Installation

1) If your local machine doesn't meet any of the above requirements, you can use the setup.sh script to install them.

```bash
setup.sh
```
1) Clone the repository:

```bash
  git clone https://github.com/venk404/StudentAPI-LocalSetup.git
  cd StudentApi-LocalSetup/
```
2) Change the directory.

```bash
  cd .\Assignment 3
```

3) ## There are one .env example files and  pyway.conf file for migartion:

- The .env example is located in the current directory.
- The  pyway.conf is located in the DB directory for migartions.


4) The following command will start the DB container, run the DB DML migrations, build the REST API, and run the REST API Docker container.
```bash
  make all
```

## If you want to perform each target individually, use the following commands
4) To start the DB container
```bash
  make start-db
```
5) Run the DB DML migrations

```bash
  make apply-migrations
```
6) Build the REST API

```bash
  make build-api
```

7) Run the REST API Docker container

```bash
  make run-api
```

8) For Deleting all the running container

```bash
  make down
```

9) Check if DB is running 
```bash
`make check-db
```

10) Check if Schema created or not
```bash
  make check-migrations
```


## Documentation(API Documentation)

- Refer to the API documentation for the endpoints listed below
```bash
  http://127.0.0.1:8000/docs
```

## Conclusions

All the expectations have been met for **Milestone 3**:

- ✅ Streamlined **one-click local development setup** for StudentAPI completed.  
- ✅ Bash functions provided to **install required tools** if not already present.  
- ✅ **Docker Compose** integration for API and dependent services implemented.  
- ✅ **Makefile targets** created to start DB, apply migrations, build API, and run API container.  
- ✅ **Automated workflow** ensures DB is running and migrations are applied before starting the API.  
- ✅ Repository fully documented with **README.md