# Dockerized Web Application Using Docker and Ubuntu Linux

## About the Project

This project is focused on learning how to containerize and deploy a simple web application using Docker.

I created a basic HTML webpage and configured an Apache web server inside a Docker container. Instead of installing and configuring Apache directly on the Ubuntu operating system, I used Docker to package the application and its required environment into a container.

Through this project, I gained practical experience with Docker images, containers, Dockerfiles, port mapping, and basic container management.

## Technologies Used

- Ubuntu Linux
- Docker
- Apache Web Server
- HTML
- Docker CLI

## Project Implementation

Here are the steps I followed to complete this project:

1. Set up an Ubuntu Linux environment.
2. Installed and configured Docker.
3. Created a simple HTML webpage.
4. Wrote a Dockerfile to install Apache and copy the website files into the image.
5. Built a custom Docker image using the Dockerfile.
6. Created and started a Docker container from the image.
7. Configured port mapping to access the website through a web browser.
8. Verified that the application was running successfully inside the container.

## Project Structure

```text
dockerized-webapp/
│
├── Dockerfile
├── index.html
└── README.md
```

## Docker Commands Used

| Command | Purpose |
|---|---|
| `docker build` | Build a Docker image |
| `docker images` | List available images |
| `docker run` | Create and run a container |
| `docker ps` | View running containers |
| `docker ps -a` | View all containers |
| `docker stop` | Stop a running container |
| `docker start` | Start a stopped container |
| `docker logs` | Check container logs |
| `docker inspect` | View container details |

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd dockerized-webapp
```

### 3. Build the Docker image

```bash
docker build -t my-webapp:v1 .
```

### 4. Run the Docker container

```bash
docker run -d -p 8080:80 --name my-container my-webapp:v1
```

### 5. Access the application

Open your browser and visit:

```text
http://localhost:8080
```

## What I Learned

Working on this project helped me understand how Docker works in a practical environment.

Some of the important things I learned include:

- The difference between Docker images and containers.
- How to write and use a Dockerfile.
- How to build custom Docker images.
- How to run and manage containers.
- How port mapping allows access to applications running inside containers.
- How Docker can simplify application deployment.

## Future Improvements

I plan to extend this project by:

- Publishing the Docker image to Docker Hub.
- Deploying the containerized application on AWS EC2.
- Exploring Docker volumes and networking.
- Integrating the project with a Jenkins CI/CD pipeline.

## Conclusion

This project was a practical introduction to Docker and containerization. It helped me understand how applications can be packaged into containers and deployed consistently across different environments.

I'm continuing to improve this project as part of my learning journey in Cloud Computing and DevOps.
