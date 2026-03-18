Overview

This project demonstrates a complete CI/CD pipeline using a Python Flask web application. The application is containerized using Docker and automated using GitHub Actions.

Features

Add and delete tasks through a web interface

Simple and clean UI

Docker containerization

Automated CI/CD pipeline

Docker image pushed to Docker Hub

Tech Stack

Python (Flask)

HTML, CSS

Docker

GitHub Actions

Setup Instructions
Run Locally
pip install -r requirements.txt
python app.py

Open in browser:

http://localhost:5000
Run with Docker
docker build -t task-manager-app .
docker run -p 5000:5000 task-manager-app
CI/CD Pipeline

The pipeline runs automatically on every push to the main branch.

Steps:

Install dependencies

Build Docker image

Push image to Docker Hub
