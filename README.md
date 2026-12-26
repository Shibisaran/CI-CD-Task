# CI-CD-Task

A Flask app on port 5050 for the ECS Fargate deployment exercise. The home page displays Application Version 1 and `/health` returns `Healthy`.

## Test locally

```sh
docker build -t myapp .
docker run --rm -p 5050:5050 myapp
```

Open http://localhost:5050/ and http://localhost:5050/health.

## Deploy on AWS

1. Create an ECR repository named `ecs-deployemt-task`, matching the name shown in the shared guide, or override `IMAGE_REPO_NAME` in CodeBuild with your actual repository name. Use mutable tags if you want successive builds to update `latest`.
2. Use an AWS CodePipeline source for CodeBuild, enable privileged mode for Docker, and use `buildspec.yml`. Give the build role ECR login, repository lookup, and push permissions. The build pushes the commit tag and `latest`, and exports `imagedefinitions.json`.
3. Use the first pushed image to create an ECS Fargate task definition and service. Set the container name to `flask-container` and container port to `5050`. Give the ECS task execution role ECR pull access. If you use a load balancer, set the target port to `5050` and the health check path to `/health`.
4. Add an Amazon ECS deploy action to CodePipeline and select the CodeBuild output artifact containing `imagedefinitions.json`.
5. Change the version text in `app.py` and push a commit. Verify that the pipeline succeeds, ECS runs a new task definition revision, and the application shows the updated version.
