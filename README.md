# Skilleo Landing Page

AWS Solutions Architect Certification practice exam landing page containerized with Docker and deployed via GitHub Actions.

## Local Development

### Using Docker Compose (Pulls from GitHub Container Registry - built by GitHub Actions):

**Start the service:**
```bash
docker-compose up -d
```

The page will be available at `http://localhost:8080`

The docker-compose.yml automatically pulls the image built and pushed by GitHub Actions to GitHub Container Registry (ghcr.io). No configuration needed!

### Stop the container:
```bash
docker-compose down
```

### View logs:
```bash
docker-compose logs -f
```

### Alternative: Build locally instead

If you want to build locally instead of pulling from Docker Hub, change the `docker-compose.yml` to use `build:` instead of `image:`.

### Alternative: Using Docker directly

#### Build the Docker image:
```bash
docker build -t skilleo-landing .
```

#### Run the container:
```bash
docker run -d -p 8080:80 --name skilleo-landing skilleo-landing
```

#### Stop and remove the container:
```bash
docker stop skilleo-landing
docker rm skilleo-landing
```

## GitHub Actions Deployment

The workflow automatically builds and pushes the Docker image to **GitHub Container Registry (ghcr.io)** on pushes to `main` or `master` branches. No additional secrets needed - uses `GITHUB_TOKEN` automatically.

### Workflow Features

- **Automatic builds** on push to main/master
- **Build verification** on pull requests (without pushing)
- **Multi-tag support** (latest, branch name, SHA)
- **Build caching** for faster builds
- **Uses GitHub Container Registry** - no external Docker Hub account needed

### Image Location

Images are pushed to: `ghcr.io/f2ka07/aws-certified-solutions-architect-certification/skilleo-landing:latest`

The docker-compose.yml automatically pulls from this location.

## Using the Image

After deployment, pull and run the image:

```bash
docker pull ghcr.io/f2ka07/aws-certified-solutions-architect-certification/skilleo-landing:latest
docker run -d -p 8080:80 ghcr.io/f2ka07/aws-certified-solutions-architect-certification/skilleo-landing:latest
```
