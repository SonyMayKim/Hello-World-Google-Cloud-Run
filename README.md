# Hello World – Google Cloud Run

### A simple Node.js application built with Express, containerized using Docker, and deployed to Google Cloud Run.

### This project demonstrates the process of building, containerizing, storing, and deploying an application using Google Cloud services.

### Technologies Used
Node.js
Express.js
Docker
Google Cloud CLI (gcloud)
Google Cloud Build
Google Artifact Registry
Google Cloud Run

### Project Structure
Hello-World-Google-Cloud-Run/
├── Dockerfile
├── index.js
├── package.json
└── README.md

## Application

### The application is a simple Express.js web server.

### It:
Listens on port 8080 by default.
Responds to HTTP GET requests at /.
Returns a greeting message.
Supports a custom greeting using the NAME environment variable.
Run Locally

### Install dependencies:
npm install


### Start the application:
npm start

### Open:
http://localhost:8080

### Expected response:
Hello World!

## Docker

### Build the Docker image:
docker build -t helloworld .


### Run the container:
docker run -p 8080:8080 helloworld

## Google Cloud Deployment

### The application was deployed using the following Google Cloud services:

Cloud Run API and Artifact Registry API were enabled.
A Docker repository was created in Artifact Registry.
Docker authentication was configured using Google Cloud CLI.
Cloud Build was used to build and upload the container image.
The container image was deployed to Google Cloud Run.
What I Learned

### Through this project, I practiced:

Building a basic backend application with Node.js and Express.
Creating Docker images using a Dockerfile.
Understanding containerization.
Working with Google Cloud CLI.
Creating repositories in Artifact Registry.
Building and uploading container images with Cloud Build.
Deploying containerized applications to Cloud Run.

## Screenshots

### Application running on Cloud Run
screenshots/CloudRun deployment successful.png)

### Google Cloud Run deployment
(screenshots/deployed app.png)
