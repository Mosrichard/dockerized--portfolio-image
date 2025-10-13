# React App Docker Deployment

This project demonstrates how to containerize a React application using Docker and serve it with Nginx.

## Dockerfile Overview

The Dockerfile uses a **multi-stage build** approach:

1. **Build Stage** (`node:18`):
   - Sets the working directory to `/app`.
   - Copies `package.json` and installs dependencies.
   - Copies the rest of the source code.
   - Builds the React app using `npm run build`.

2. **Production Stage** (`nginx:alpine`):
   - Copies the built files from the build stage to Nginx's default HTML directory.
   - Exposes port `80`.
   - Starts Nginx in the foreground.

## How to Build and Run

### Build the Docker Image

```bash
docker build -t react-nginx-app .


Run the Container

docker run -p 80:80 react-nginx-app
