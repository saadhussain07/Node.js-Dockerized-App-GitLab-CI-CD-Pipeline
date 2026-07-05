# Node.js Dockerized App — GitLab CI/CD Pipeline

> A fully containerized Node.js + Express + MongoDB application with a GitLab CI/CD pipeline that automatically builds a Docker image, pushes it to Docker Hub, and deploys the container — all triggered by a single git push.

**Author:** Muhammad Saad Hussain | [@saadhussain07](https://github.com/saadhussain07)  
**LinkedIn:** [muhammad-saad-hussain](https://www.linkedin.com/in/muhammad-saad-hussain-28435b3a2/)  
**Part of:** [GitLab CI/CD Projects](https://github.com/saadhussain07/gitlab-cicd-projects)

---

## Pipeline Flow

```
git push → GitLab CI → Docker Build → Push to Docker Hub → Deploy Container
```

Every push to `main` builds a fresh Docker image, pushes it to Docker Hub, and redeploys the containerized application automatically.

---

## Project Structure

```
nodejs-dockerized-app/
├── .gitlab-ci.yml       # GitLab CI/CD pipeline — build, push, deploy
├── Dockerfile           # Container image definition
├── server.js            # Express + MongoDB application
├── package.json         # Node.js dependencies
├── package-lock.json
├── public/              # Static assets
└── README.md
```

---

## Application Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB |
| Containerization | Docker |
| Registry | Docker Hub |
| CI/CD | GitLab CI/CD (self-hosted) |

---

## Dockerfile

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .

EXPOSE 5050

CMD ["node", "server.js"]
```

Multi-stage or slim Alpine base keeps image size minimal.

---

## GitLab CI/CD Pipeline

Defined in `.gitlab-ci.yml` — 3 stages: build → push → deploy:

```yaml
stages:
  - build
  - push
  - deploy

variables:
  IMAGE_NAME: saadhussain07/nodejs-app
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

build:
  stage: build
  script:
    - docker build -t $IMAGE_NAME:$IMAGE_TAG .
    - docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest

push:
  stage: push
  script:
    - echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin
    - docker push $IMAGE_NAME:$IMAGE_TAG
    - docker push $IMAGE_NAME:latest
  only:
    - main

deploy:
  stage: deploy
  script:
    - docker stop nodejs-app || true
    - docker rm nodejs-app || true
    - docker pull $IMAGE_NAME:latest
    - docker run -d --name nodejs-app
        -p 5050:5050
        -e MONGO_URL=$MONGO_URL
        $IMAGE_NAME:latest
  only:
    - main
```

---

## Required GitLab CI/CD Variables

Set these under **Settings → CI/CD → Variables** in GitLab:

| Variable | Description |
|----------|-------------|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token |
| `MONGO_URL` | MongoDB connection string |

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MONGO_URL` | MongoDB connection string | `mongodb://admin:qwerty@mongo:27017/apnacollege-db` |
| `PORT` | Application port | `5050` |

---

## Local Setup

```bash
# Clone
git clone https://github.com/saadhussain07/gitlab-cicd-projects
cd gitlab-cicd-projects/nodejs-dockerized-app

# Run with Docker Compose (app + MongoDB)
docker compose up -d

# OR run manually
docker build -t nodejs-app .
docker run -d \
  -p 5050:5050 \
  -e MONGO_URL="mongodb://localhost:27017/mydb" \
  --name nodejs-app \
  nodejs-app

# App runs at http://localhost:5050
```

---

## Key Difference vs `node_js_app`

| Feature | `node_js_app` | `nodejs-dockerized-app` |
|---------|--------------|------------------------|
| Deployment | Direct on runner | Docker container |
| Portability | Runner-dependent | Runs anywhere with Docker |
| Image registry | None | Docker Hub |
| Pipeline stages | build, test, deploy | build, push, deploy |
| Rollback | Manual | Docker image tag rollback |

The dockerized version is **environment-independent** — the Docker image carries all dependencies, making it deployable on any machine, Kubernetes cluster, or cloud platform.

---

## Self-Hosted GitLab Setup

```bash
# GitLab Server (port 8000)
docker run -d --name gitlab-server \
  -p 8000:80 \
  gitlab/gitlab-ce:latest

# GitLab Runner (registered with shell executor)
docker run -d --name gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest
```

Mounting `/var/run/docker.sock` lets the runner execute Docker commands on the host — enabling Docker-in-Docker builds.

---

## Related Projects in This Repo

| Project | Description |
|---------|-------------|
| `node_js_app` | Same app without Docker — direct deployment |
| `flask-web-cicd` | Flask web app CI/CD |
| `blog-app-gitlab-ci` | Blog app with GitLab CI |
| `static-site-cicd(dockerized)` | Static site containerized |
| `php-web-automate-deploy` | PHP auto-deployment |

---

## Related Repositories

- [🦊 GitLab CI/CD Projects](https://github.com/saadhussain07/gitlab-cicd-projects)
- [⚙️ Jenkins Pipeline](https://github.com/saadhussain07/jenkins-pipeline)
- [📊 K8s Monitoring Stack](https://github.com/saadhussain07/k8s-monitoring-stack)
- [🌐 RocketDevOps](https://rocketdevops.vercel.app)

---

<p align="center">⭐ Star this repo if it helped you!</p>