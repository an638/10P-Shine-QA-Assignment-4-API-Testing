# Assignment No. 4 – API Testing

## Project Overview

This project performs functional API testing using Postman and basic performance testing using Apache JMeter.

The API used in this project is JSONPlaceholder, a free public REST API.

## Tools and Technologies

- Postman
- Apache JMeter
- JSONPlaceholder REST API
- Java (required for JMeter)

## API Base URL

https://jsonplaceholder.typicode.com

## Postman Testing

The following API requests are included:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /posts | Retrieve all posts |
| GET | /posts/1 | Retrieve a single post |
| POST | /posts | Create a new post |
| PUT | /posts/1 | Update an existing post |
| DELETE | /posts/1 | Delete a post |

Automated tests validate:

- HTTP status codes
- Response time
- Response structure
- Required response fields
- Expected field values

## JMeter Performance Testing

A basic load test was performed using Apache JMeter.

Configuration:

- Threads (Users): 10
- Ramp-Up Period: 5 seconds
- Loop Count: 5
- Total Requests: 50

Listeners used:

- View Results Tree
- Summary Report

Performance metrics analyzed:

- Average response time
- Minimum response time
- Maximum response time
- Throughput
- Error percentage

## How to Run Postman Tests

1. Open Postman.
2. Import the JSON collection from the Postman folder.
3. Import the environment JSON file.
4. Select JSONPlaceholder Environment.
5. Open the collection.
6. Run the collection using Collection Runner.
7. Review the automated test results.

## How to Run JMeter Tests

1. Install Java and Apache JMeter.
2. Open Apache JMeter.
3. Open the JMeter folder.
4. Load JSONPlaceholder_Load_Test.jmx.
5. Click the Start button.
6. View the results in View Results Tree and Summary Report.

## Project Structure

- Postman: API collection and environment.
- JMeter: Performance test plan and results.
- Screenshots: Testing evidence.
- README.md: Project documentation.

## Note

JSONPlaceholder is a fake online REST API. POST, PUT, and DELETE requests return simulated responses and do not permanently modify the server's stored data.