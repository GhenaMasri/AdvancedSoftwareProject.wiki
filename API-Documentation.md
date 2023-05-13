This page provides detailed information about APIs endpoints and functionalities.
### - Application Submission API:
  Endpoint: POST/ApplicationSubmission/:userId/:jobID
  This endpoint allows users to submit job applications along with their resume and cover letter.

  **Parameters:**

1. userId : The ID of the user submitting the application.
2. jobID : The ID of the job to which the application is being submitted.

  **Request Body:**

   The request body should contain the following parameters:

   id: The ID of the application.

 **Request Files:**

  The request should include the following files:

  resume: The resume file in PDF format.
  coverletter: The cover letter file in PDF format.

  **Response:**

  If the operation is successful, the response will be:

  Status: 200 OK
  Body: "row inserted into database applications table"

  **Implementation:**

  The endpoint implementation involves processing the request parameters, extracting the necessary data, and inserting it into the database.
  The userId and jobID are extracted from the path parameters, while the id is obtained from the request body. The resume and coverletter files are 
  accessed from the request files.
  The extracted data is then inserted into the applications table in the database using an SQL query.

### - Job Search API:

  this API is for searching for a job, the users can search using different filters such as salary, title and location, and we have separated APIs for 
  each filter.

  **1. location filter:**

 **Endpoint:**
  GET /JobSearch/loc/:location
  This endpoint retrieves job listings based on the specified location.

  **Parameters:**

  location: The location to search for job listings.

  **Response:**

  If the operation is successful, the response will contain an array of job listings matching the specified location.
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

  title (path parameter): The job title to search for.

  **Response:**

  If the operation is successful, the response will contain an array of job listings matching the specified job title.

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

  salary (path parameter): The salary to search for.

  Response:

  If the operation is successful, the response will contain an array of job listings matching the specified salary.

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

### - Login API:
  this API is for users to log in to the application using their name and password. here is a description of the functionality:

  **Endpoint:** 
  POST /login
  This endpoint allows users to log in by verifying their username and password.

  **Request:**

  The request body should contain the following parameters:

  name: The username of the user.
  password: The password of the user.

  **Response:**

  If the login is successful, the response will contain a JSON object with a JWT token.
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








