# Flask DevOps CI/CD Project

Simple Python Flask application deployed using Docker and Jenkins pipeline.

## Run locally

```bash
docker build -t flask-devops-app .
docker run -p 5000:5000 flask-devops-app
```

Open http://localhost:5000
