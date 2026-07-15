# Deployment Guide

This guide will help you deploy the static site in under 5 minutes.

## Requirements
- Docker must be installed on your machine.
- Git installed for version control.
- A Render account for deployment.

## Steps

1. **Clone the Repository**
   ```bash
   git clone <your-repo-url>
   cd <your-repo-directory>
   ```

2. **Build the Docker Image**
   ```bash
   docker build -t my-static-site .
   ```

3. **Run the Docker Container**
   ```bash
   docker run -d -p 80:80 my-static-site
   ```

4. **Deploy to Render**
   - For automatic deployment via GitHub Actions, push changes to the `main` branch:
   ```bash
   git add .
   git commit -m "Prepare for deployment"
   git push origin main
   ```