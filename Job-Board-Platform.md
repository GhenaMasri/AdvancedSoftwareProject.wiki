Welcome to the job board platform project documentation! This wiki provides an overview of the application, its architecture, and instructions on how to use it.

## Overview
Job board platform is an application that is designed to help people find jobs and also to help companies and employers to find employees in an easy way. It provides a very efficient search method the is user-friendly and not complicated. Our aim was to create this platform in a way that suits different users, and we took in consideration the different varieties that will deal with our app.

## Application Architecture 
The job board platform application follows the RESTful API architecture, without a frontend but with a backend powered by Node.js. The following components made up the application:

1- Backend: The server-side of job board platform, implemented using Node.js. It provides RESTful API endpoints for tasks and users.

2- Database: job board platform utilizes the xampp mysql database to store jobs, users and applications data securely.

## Technologies used 

Job Board Platform makes use of the following technologies:

1- Node.js: is a JavaScript runtime used to create scalable server-side and networking applications via [virtual private servers]. It offers non-blocking 
   input/output (I/O) operations and is built on event-driven, asynchronous architecture to help developers create various projects efficiently and 
   easily.

2- xampp-mysql: MySQL Database is a client/server system that consists of a multithreaded SQL server that supports different back ends, several different 
   client programs and libraries, administrative tools, and a wide range of application-programming interfaces (APIs).

## Installation and usage 

To use Job Board Platform, follow these steps:

1- Clone the Job Board Platform repository from GitHub: git clone https://github.com/GhenaMasri/AdvancedSoftwareProject.git

2- open xampp, start the connection of apache and MySQL. For the first time create a new database, name: advancedsoftwareproject and import the tables from 'mysqlfiles' folder.

3- Run the server on vs code terminal by writing: node index.js

4- Access Job Board Platform in your web browser at http://localhost:3000/. For detailed API documentation, please refer to the https://github.com/GhenaMasri/AdvancedSoftwareProject/wiki/API-Documentation page for detailed information about Job Board Platform's backend API, including available endpoints, request parameters, and responses.




