Hello World – Google Cloud Run
Description

A simple Node.js application built with Express, containerized using Docker, and deployed to Google Cloud Run.

The project demonstrates the process of deploying a containerized application to Google Cloud.
Technologies

    Node.js
    Express.js
    Docker
    Google Artifact Registry
    Google Cloud Build
    Google Cloud Run
    Google Cloud CLI

Project Structure

    index.js – Express application.
    package.json – Application dependencies and scripts.
    Dockerfile – Docker image configuration.

Deployment Process

    Enable Cloud Run and Artifact Registry APIs.
    Create an Artifact Registry Docker repository.
    Configure Docker authentication.
    Build the Docker image using Google Cloud Build.
    Push the image to Artifact Registry.
    Deploy the container image to Cloud Run.

Run Locally

Install dependencies:
bash

npm install

Start the application:
bash

npm start

The application listens on port 8080 by default.
Deployment

The application was deployed to Google Cloud Run using Google Cloud CLI.
What I Learned

    Creating a Node.js application with Express.
    Writing a Dockerfile.
    Building container images.
    Using Artifact Registry to store Docker images.
    Using Cloud Build to build and publish images.
    Deploying containerized applications to Cloud Run.
    Working with Google Cloud CLI.
