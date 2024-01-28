# RSA JWT Generator and Validator
This repository contains a Java application that can be used to generate and validate RSA256 JWT tokens. The application is designed to be easy to use and can be integrated into any Java application.
# Getting Started
To get started with the application, follow these steps:
* Clone the repository to your local machine.
* Open the project in your favorite Java IDE.
* Follow the step in Readme to generate certificate
* Build the project using Maven.
* Run the application.
# Usage
The application generates a JWT token using an existing private key and RS256 algorithm. The token is generated using the following claims: issuer, subject and user. The token is signed using the private key and the RS256 algorithm.
The application also provides a method to validate the JWT token. The method takes the token as input and prints out the details if the token is valid.