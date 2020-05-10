# Deployment
After cloning our GitHub project, you can proceed with Local Deployment (for development) or Heroku Deployment (for production). For both deployment approaches, we uses [Docker](https://www.docker.com/products/docker-desktop) and [Docker Compose](https://docs.docker.com/desktop/) for easier set-up

**Note: The required YOLOv3 pre-trained weights will be downloaded when building the Docker Images. As a result, the building of Docker Images can take up to 15 ~ 20 mins**

## 1. Local Deployment

### 1.1 Build Dockers

```bash
### (Re-)Building the Docker Images
$ docker-compose build
```

### 1.2 Starting Docker Containers
```bash
## Deploying Containers
$ docker-compose up

## Deploying Containers (In Detach Mode)
$ docker-compose up -d
```

## 1.3 Stopping Docker Containers
```bash
## Deploying Containers
$ docker-compose down
```