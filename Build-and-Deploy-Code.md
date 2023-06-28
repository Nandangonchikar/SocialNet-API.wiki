# Build and Deploy Code

This repository contains code for building and deploying a project. The code is designed to run on Ubuntu systems and utilizes GitHub Actions for automation. The build process includes setting up the required environment variables, running tests, and optionally building and pushing a Docker image to Docker Hub. The deployment step is currently configured for deploying to either Heroku or Ubuntu.

## Workflow

The workflow defined in the code is triggered on `push` and `pull_request` events. It consists of two jobs: `build` and `deploy`. The `deploy` job depends on the `build` job and runs after it.

### Job 1: Build

This job is responsible for building the project. It runs on an `ubuntu-latest` environment and sets up the necessary environment variables. It also starts a PostgreSQL service for testing purposes. The following steps are performed:

1. **Pulling git repo to runner Ubuntu machine**: The repository is cloned to the runner machine using the `actions/checkout@v2` action.
2. **Say hi to the world**: A simple step to demonstrate the workflow. It echoes "Hello World" as a placeholder.
3. **Install Python version 3.9**: The required Python version (3.9) is installed using the `actions/setup-python@v2` action.
4. **Update pip**: The pip package manager is upgraded to the latest version.
5. **Install dependencies**: The project dependencies specified in the `requirements.txt` file are installed.
6. **Run tests with pytest**: The project tests are executed using pytest. The pytest package is installed, and the tests are run.
7. (Optional) **Build and push Docker image**: The code includes commented-out steps for building and pushing a Docker image to Docker Hub. These steps can be uncommented and configured with the necessary secrets to enable automatic Docker image creation and push.

### Job 2: Deploy

The `deploy` job is triggered after the `build` job completes successfully. It runs on an `ubuntu-latest` environment and is responsible for deploying the project to production. The current code includes a placeholder step that echoes a message indicating the need to add deployment commands for either Heroku or Ubuntu. This step should be customized based on your deployment target.

Please note that the deployment section of the code is commented out, and you need to uncomment and configure the appropriate deployment commands according to your deployment platform (Heroku or Ubuntu).

## Environment Variables

The `build` job relies on the following environment variables, which should be configured in the GitHub Actions settings page and kept as secrets:

- `DATABASE_HOSTNAME`: Hostname for the database server.
- `DATABASE_PORT`: Port number for the database connection.
- `DATABASE_PASSWORD`: Password for accessing the database.
- `DATABASE_NAME`: Name of the database to be used.
- `DATABASE_USERNAME`: Username for the database connection.
- `SECRET_KEY`: Secret key used for cryptographic operations.
- `ALGORITHM`: Algorithm used for encryption.
- `ACCESS_TOKEN_EXPIRE_MINUTES`: Expiration time for access tokens.

## Continuous Delivery

The code includes a section for continuous delivery, where the `build` job builds and pushes a Docker image to Docker Hub. The necessary steps for logging in to Docker Hub, setting up Docker Buildx, and building and pushing the image are commented out. To enable this functionality, please uncomment the relevant steps and provide the appropriate secrets for Docker Hub authentication.

