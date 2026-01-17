# Skilleo Landing Page

AWS Solutions Architect Certification practice exam landing page containerized with Docker and deployed via GitHub Actions.

## Local Development

### Build the Docker image:
```bash
docker build -t skilleo-landing .
```

### Run the container:
```bash
docker run -d -p 8080:80 --name skilleo-landing skilleo-landing
```

The page will be available at `http://localhost:8080`

### Stop and remove the container:
```bash
docker stop skilleo-landing
docker rm skilleo-landing
```

## GitHub Actions Deployment

The workflow automatically builds and pushes the Docker image to Docker Hub on pushes to `main` or `master` branches.

### Required Secrets

Add these secrets to your GitHub repository (Settings → Secrets and variables → Actions):

- `DOCKER_USERNAME`: Your Docker Hub username
- `DOCKER_PASSWORD`: Your Docker Hub password or access token

### Workflow Features

- **Automatic builds** on push to main/master
- **Build verification** on pull requests (without pushing)
- **Multi-tag support** (latest, branch name, SHA)
- **Build caching** for faster builds

## Using the Image

After deployment, pull and run the image:

```bash
docker pull <your-username>/skilleo-landing:latest
docker run -d -p 8080:80 <your-username>/skilleo-landing:latest
```
