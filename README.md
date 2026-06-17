# Task Management and Data Pipeline System
A comprehensive task management and data pipeline system, designed to demonstrate a complete enterprise-level application with multiple components, including a task management system, data pipeline, and web API server.

## Project Description
This project showcases a task management system built with Java, a data pipeline module written in Python, and a web API server implemented in Node.js. The task management system utilizes object-oriented programming principles, concurrency structures, and advanced Java features to manage tasks with varying priorities and statuses. The data pipeline module simulates an extraction, transformation, and loading (ETL) process, generating mock sales data, aggregating metrics, and outputting the results. The web API server provides a RESTful interface for user management, using an in-memory database for simplicity.

## Tech Stack
* **Programming Languages:** Java, Python, JavaScript (Node.js)
* **Frameworks and Libraries:**
	+ Java: Java Standard Library
	+ Python: `json`, `csv`, `random`, `uuid`, `logging`, `dataclasses`
	+ Node.js: `http`, `url`
* **Database:** In-memory database (Node.js)

## Directory Structure
```markdown
.
├── TaskManagementSystem.java
├── StringProcessor.cpp
├── data_pipeline.py
├── file_io.c
├── main.c
├── item.h
├── server.js
├── .gitignore
├── inventory.h
├── file_io.h
├── Makefile
├── utils.c
├── utils.h
├── item.c
└── inventory.c
```

## Installation and Startup
1. Clone the repository: `git clone https://github.com/your-repo/your-repo.git`
2. Navigate to the project directory: `cd your-repo`
3. Compile the Java task management system: `javac TaskManagementSystem.java`
4. Run the Java task management system: `java TaskManagementSystem`
5. Run the Python data pipeline module: `python data_pipeline.py`
6. Start the Node.js web API server: `node server.js`

## Usage and API Examples
### Task Management System
* Create a new task: `Task task = new Task(1, "Example Task", "This is an example task", TaskPriority.MEDIUM);`
* Update task status: `task.setStatus(TaskStatus.IN_PROGRESS);`
* Print task details: `System.out.println(task.toString());`

### Data Pipeline Module
* Generate mock sales data: `DataPipeline pipeline = new DataPipeline(); pipeline.generate_data();`
* Process and aggregate sales data: `pipeline.process_data();`

### Web API Server
* Get all users: `GET /users`
* Get user by ID: `GET /users/:id`
* Create a new user: `POST /users` with JSON payload `{ "name": "John Doe", "role": "Admin" }`

## Contributing
Contributions are welcome! Please submit a pull request with your changes and a brief description of the modifications.

## License
This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.