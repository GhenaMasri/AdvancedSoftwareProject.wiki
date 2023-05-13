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

  ****Request Files:****

  The request should include the following files:

  resume: The resume file in PDF format.
  coverletter: The cover letter file in PDF format.

  **** Response:****

  If the operation is successful, the response will be:

  Status: 200 OK
  Body: "row inserted into database applications table"

  **** Implementation:****

  The endpoint implementation involves processing the request parameters, extracting the necessary data, and inserting it into the database.
  The userId and jobID are extracted from the path parameters, while the id is obtained from the request body. The resume and coverletter files are 
  accessed from the request files.
  The extracted data is then inserted into the applications table in the database using an SQL query.
