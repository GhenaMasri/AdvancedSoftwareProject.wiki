This page provides detailed information about APIs endpoints and functionalities.
### - Application Submission API:
  **Endpoint:** 
  POST/ApplicationSubmission/:userId/:jobID

  This endpoint allows users to submit job applications along with their resume and cover letter.

  **Parameters:**
1. userId : The ID of the user submitting the application.
2. jobID : The ID of the job to which the application is being submitted.

  **Request Body:**
   The request body should contain the following parameters:
   id: The ID of the application.

 **Request Files:**
  The request should include the following files:
  - resume: The resume file in PDF format.
  - coverletter: The cover letter file in PDF format.

  **Response:**
  -  If the operation is successful, the response will be:
     Status: 200 OK

  **Body:** 
  "row inserted into database applications table"

  **Implementation:**

  The endpoint implementation involves processing the request parameters, extracting the necessary data, and inserting it into the database.
  The userId and jobID are extracted from the path parameters, while the id is obtained from the request body. The resume and coverletter files are 
  accessed from the request files.
  The extracted data is then inserted into the applications table in the database using an SQL query.

### - Get Applications API:
  this API is for retrieving jobs applications according to the job id and the employer id.

  **Endpoint:**
  GET /getApplications/:employeerID/:jobID

  **Description:** 
  Retrieves applications and related data for a specific employer and job.

  **Parameters:**

  - employeerID: The ID of the employer.
  - jobID: The ID of the job.

  **Response:**
  The API returns a JSON object with the following structure:

  {
  "resumes": ["resumePath1", "resumePath2", ...],
  "coverletters": ["coverletterPath1", "coverletterPath2", ...],
  "otherData": [
    {
      "title": "jobTitle1",
      "employee_id": "employeeID1",
      "employee_name": "employeeName1",
      "employee_email": "employeeEmail1",
      "employee_phone": "employeePhone1",
      "description": "jobDescription1",
      "requirements": "jobRequirements1",
      "salary": "jobSalary1",
      "location": "jobLocation1",
      "rate": "jobRate1"
    },
    {
      "title": "jobTitle2",
      "employee_id": "employeeID2",
      "employee_name": "employeeName2",
      "employee_email": "employeeEmail2",
      "employee_phone": "employeePhone2",
      "description": "jobDescription2",
      "requirements": "jobRequirements2",
      "salary": "jobSalary2",
      "location": "jobLocation2",
      "rate": "jobRate2"
    },
    ...
  ]
  }
  - resumes (array of strings): An array of paths to the resume files related to the applications.
  - coverletters (array of strings): An array of paths to the cover letter files related to the applications.
  - otherData (array of objects): An array of objects containing other data related to the applications. Each object represents an application and 
    includes the following properties:
    - title: The title of the job.
    - employee_id : The ID of the employee.
    - employee_name : The name of the employee.
    - employee_email : The email address of the employee.
    - employee_phone : The phone number of the employee.
    - description: The description of the job.
    - requirements: The requirements of the job.
    - salary: The salary of the job.
    - location: The location of the job.
    - rate: The rate of the application (employee).

### - Manage Applications By Giving Rate API:
  
  **Endpoint:**
  PUT /setRate/:ApplicationID

  **Description:**
  Updates the rating for a specific job application.

  **Parameters:**
  ApplicationID: The ID of the job application.

  **Request Body:**
  The API expects a JSON object in the request body with the following structure:
  {
  "rate": 3
  }

   - rate: The rating to be set for the job application. It should be a number between 0 and 5 (inclusive).
  
  **Response:**
  - If the rating is successfully updated, the API will respond with a string message: "Rate added successfully".
  - If the rating value is not within the range of 0 to 5, the API will respond with the string message: "Please Enter A Rate Between 0 and 5".
  - If an error occurs during the database update operation, an error message will be logged to the console.

### - Get Employee With Maximum Rate API:

  **Endpoint:** 
  GET /FilterEmployeeWithMaxRate/:jobID

  **Description:** 
  Retrieves the employee(s) with the maximum rate for a specific job.

  **Parameters:**
  - jobID: The ID of the job.

  **Response:**
  The API returns an array of objects representing the employee(s) with the maximum rate. Each object has the following structure:
  
  [
  {
    "id": "employeeID1",
    "name": "employeeName1",
    "email": "employeeEmail1",
    "phone_number": "employeePhoneNumber1",
    ...
  },
  {
    "id": "employeeID2",
    "name": "employeeName2",
    "email": "employeeEmail2",
    "phone_number": "employeePhoneNumber2",
    ...
  },
  ...
  ]
  - id: The ID of the employee.
  - name: The name of the employee.
  - email: The email address of the employee.
  - phone_number: The phone number of the employee.

### - Sending Emails API:
  **Endpoint:** 
  POST /SendEmails

  **Description:**
  Sends emails to employees with the maximum rate to start the interviewing process.

  **Request Body:**
  The API does not expect any data in the request body.

  **Response:**
  - If the emails list is not empty and the emails are successfully sent, the API will respond with a JSON object and a status code of 200:
    {
      "message": "Emails sent successfully."
    }
  - If the emails list is empty, the API will respond with a string message: "emails list is empty".
  - If an error occurs during the email sending process, the API will respond with a JSON object and a status code of 500:
    {
      "error": "An error occurred while sending emails."
    }

### - Employer manages the platform API:

   1- Employer adds information to the job table:

     Endpoint:
     POST /post/:employeerID

     Description:
     Creates a new job posting for a specific employer.

     Parameters:
     - employeerID (string): The ID of the employer.

     Request Body:
     The API expects a JSON object in the request body with the following structure:

     {
       "id": "jobID",
       "title": "jobTitle",
       "description": "jobDescription",
       "requirements": "jobRequirements",
       "salary": "jobSalary",
       "location": "jobLocation"
     }

     - id: The ID of the job.
     - title: The title of the job.
     - description: The description of the job.
     - requirements: The requirements of the job.
     - salary: The salary of the job.
     - location: The location of the job.
   
     Response:

     - If the job posting is successfully created, the API will respond with the string message: "POSTED".
     - If an error occurs during the database insertion operation, an error message will be logged to the console.

   2- Update salary API:

     Endpoint:
     PUT /updateSalary/:employerID/:id

     Description:

     Updates the salary of a specific job for a specific employer.

     Parameters:

     - employerID (string): The ID of the employer.
     - id (string): The ID of the job.

     Request Body:

     The API expects a JSON object in the request body with the following structure:
     {
       "salary": "newSalary"
     }
      - salary: The new salary value to be updated for the job.

     Response:

     - If the job's salary is successfully updated, the API will respond with the string message: "Job updated salary successfully".
     - If an error occurs during the database update operation, an error message will be logged to the console and the API will respond with the string 
       message: "Error updating job".

   3- Update description API:

     Endpoint:

     PUT /updateDescription/:employerID/:id

     Description:

     Updates the description of a specific job for a specific employer.

     Parameters:

     - employerID (string): The ID of the employer.
     - id (string): The ID of the job.

     Request Body:

     The API expects a JSON object in the request body with the following structure:
     {
       "description": "newDescription"
     }
     - description: The new description value to be updated for the job.

     Response:

     - If the job's description is successfully updated, the API will respond with the string message: "Job updated description successfully".
     - If an error occurs during the database update operation, an error message will be logged to the console and the API will respond with the string 
       message: "Error updating job".

   4- Update requirements API:

     Endpoint:

     PUT /updateRequirements/:employerID/:id

     Description:

     Updates the requirements of a specific job for a specific employer.

     Parameters:

     - employerID (string): The ID of the employer.
     - id (string): The ID of the job.

     Request Body:

     The API expects a JSON object in the request body with the following structure:
     {
       "requirements": "newRequirements"
     }
     - requirements: The new requirements value to be updated for the job.

     Response:

     - If the job's requirements are successfully updated, the API will respond with the string message: "Job updated requirements successfully".
     - If an error occurs during the database update operation, an error message will be logged to the console and the API will respond with the string 
       message: "Error updating job".

   5- Update location API:

     Endpoint:

     PUT /updateLocation/:employerID/:id

     Description:

     Updates the location of a specific job for a specific employer.

     Parameters:

     - employerID: The ID of the employer.
     - id: The ID of the job.

     Request Body:

     The API expects a JSON object in the request body with the following structure:
     {
       "location": "newLocation"
     }
     - location: The new location value to be updated for the job.

     Response:

     - If the job's location is successfully updated, the API will respond with the string message: "Job updated location successfully".
     - If an error occurs during the database update operation, an error message will be logged to the console and the API will respond with the string 
       message: "Error updating job".

   6- Delete job API:

     Endpoint:

     DELETE /delete/:employerID/:id

     Description:

     Deletes a specific job and its associated applications from the database. This operation can only be performed by an employer.

     Parameters:

     - employerID: The ID of the employer.
     - id: The ID of the job to be deleted.

     Response:

     - If the job and its associated applications are successfully deleted, the API will respond with the string message: "Table Job deleted from 
       applications&jobs successfully".
     - If an error occurs during the deletion operation, an error message will be logged to the console.
 

### - Job Search API:

  this API is for searching for a job, the users can search using different filters such as salary, title and location, and we have separated APIs for 
  each filter.

  **1. location filter:**

  **Endpoint:**
  GET /JobSearch/loc/:location
  This endpoint retrieves job listings based on the specified location.

  **Parameters:**
  - location: The location to search for job listings.

  **Response:**

  - If the operation is successful, the response will contain an array of job listings matching the specified location.
    example response in json:
  [
  {
    "id": 23,
    "title": "Engineer",
    "description": "computer engineer"
    "requirements": "with 5 years experience"
    "location": "Nablus",
    "salary": "1000"
    "Employer id": 1
  },
  ]

  **2. title filter**

  **Endpoint:** 
  GET /JobSearch/tit/:title
  This endpoint retrieves job listings based on the specified job title.

  **Parameters:**
  - title (path parameter): The job title to search for.

  **Response:**
  - If the operation is successful, the response will contain an array of job listings matching the specified job title.

  Example response:
  [
  {
    "id": 23,
    "title": "Engineer",
    "description": "computer engineer"
    "requirements": "with 5 years experience"
    "location": "Nablus",
    "salary": "1000"
    "Employer id": 1
  },
  ]
  
  **3. salary filter:**

  **Endpoint:**
  GET /JobSearch/sal/:salary
  This endpoint retrieves job listings based on the specified salary.

  **Parameters:**
  - salary (path parameter): The salary to search for.

  **Response:**

  - If the operation is successful, the response will contain an array of job listings matching the specified salary.

  Example response:
   [
   {
    "id": 23,
    "title": "Engineer",
    "description": "computer engineer"
    "requirements": "with 5 years experience"
    "location": "Nablus",
    "salary": "1000"
    "Employer id": 1
   },
   ]
### - Save search results API:
  Endpoint:
  /saved/:id

  Method: POST

  Parameters:
  - id (path parameter): The ID associated with the file to be saved.

  Response:
  - Status 200: If the file is not empty, it will be inserted into the database using the insertFileIntoDatabase function. The response will be "inserted 
  successfully".
  - Status 200: If the file is empty, the response will be "file is empty".
  
  **insertFileIntoDatabase function:**

  Function: insertFileIntoDatabase(idd, filename)

  Description:
  This function is responsible for inserting file content into a database table called "save".

  Parameters:
  - idd: The ID associated with the file to be saved.
  - filename: The file content to be inserted into the database.

  Database Table Structure:
  - Table Name: save
  Columns:
  - row_id: The row ID in the table.
  - title: The title associated with the file content.
  - id: The ID associated with the file.

  results: The file content to be stored in the database.
  
  Behavior:
  The function prepares an SQL statement using the INSERT INTO syntax to insert the file content into the save table.
  It converts the filename into JSON format using JSON.stringify() to store it as a JSON string in the results column.
  The function executes the SQL query using the con.query() function provided by the database connection object.
  If an error occurs during the database insertion, it will be logged to the console.
  If the insertion is successful, a success message will be logged to the console, and the counter variable will be incremented.

### - Login API:
  this API is for users to log in to the application using their name and password. here is a description of the functionality:

  **Endpoint:** 
  POST /login
  This endpoint allows users to log in by verifying their username and password.

  **Request:**
  The request body should contain the following parameters:
  - name: The username of the user.
  - password: The password of the user.

  **Response:**
  - If the login is successful, the response will contain a JSON object with a JWT token.
  Example response in json:

  {
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwidXNlcm5hbWUiOiJhZG1pbiJ9.T5W1YVv41U3MmyrAT9rnpFCxZ59Rl1D0i1PY1tOkobM"
  }

  **Implementation:**
  The endpoint implementation involves retrieving the username and password from the request body and comparing them with the data stored in the 
  database.

  First, a query is executed to find the user in the database based on the provided username. If there is an error during the query execution, an error 
  response is sent.
  If no user is found with the provided username, an error response is sent indicating an invalid username.
  If a user is found, their password is compared with the provided password. If they do not match, an error response is sent indicating an invalid 
  password.
  If the username and password are valid, a JWT token is created using the jsonwebtoken library. The token contains the user's ID and username.
  Finally, the token is sent back to the client in the response.

  This API verifies the provided username and password, generates a JSON Web Token (JWT) if the credentials are valid, and sends the token back to the 
  client.








