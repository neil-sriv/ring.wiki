# Ring

We plan to build the application using [Architecture] style. 

## Architecture Diagram
![image](https://github.com/user-attachments/assets/8c3ded8b-ad1b-45c5-9c61-0a7a87e982a1)

## Technologies

The list of technologies we use to build the application are as follows:

| Technology   | Purpose                         |
| ------------ | ------------------------------- |
| [Python]     | [Backend Programming Language]  |
| [Postgres]   | [Database]                      |
| [FastAPI]    | [Backend Server & Framework]    |
| [React]      | [Frontend]                      |
| [Vite]       | [Frontend Development Server]   |
| [Typescript] | [Frontend Programming Language] |
| [Nginx]      | [Reverse Proxy]                 |
| [Celery]     | [Asynchronous Task Framework]   |
| [Redis]      | [Celery Broker]                 |
| [Docker]     | [Containerization Framework]    |
| [AWS EC2]    | [Server Hosting]                |

## Non-functional Requirements

Non-functional requirement for the project are:

| Quality Attribute | Description                                                  | Target                                                       |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| [Performance]     | [Transaction Response Time]                                  | [2 seconds]                                                  |
| [Availability]    | [System Uptime]                                              | [99.9]                                                       |
| [Throughput]      | [Number of requests/transactions per second at peak time]    | [1000 RPS]                                                   |
| [Auditability]    | [Ability of the application to show what has happened to it, who did it and when] | [A log file that captures the event with the timestamp]      |
| [Reliability]     | [Mean time to recovery]                                      | [System should be able to recover from failure under 5 mins] |
| [Usability]       | [Usability can be described as the capacity of a system to provide a condition for its users to perform the tasks safely, effectively, and efficiently while enjoying the experience] | [Browsers: Chrome, IE, Firefox] <br />[Screen Size]          |
