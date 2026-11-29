# CI/CD Tools and Practices Final Project

![Build Status](https://github.com/prajwalpatil26/crsr-ci-cd/actions/workflows/workflow.yml/badge.svg)

This repository contains the **Hit Counter Service** microservice and its CI/CD automation using **GitHub Actions**, **Tekton**, and **OpenShift Pipelines** for the Coursera course **CI/CD Tools and Practices**.

## Project Details

- **Project Name:** CI/CD Tools and Practices Final Project — Hit Counter Service
- **Repository:** [prajwalpatil26/crsr-ci-cd](https://github.com/prajwalpatil26/crsr-ci-cd)
- **Language / Framework:** Python 3.9, Flask, Nose, Flake8
- **CI/CD Stack:** GitHub Actions (`.github/workflows/workflow.yml`) and Tekton / OpenShift Pipelines (`.tekton/`)

## Setup

After entering the lab environment you will need to run the `setup.sh` script in the `./bin` folder to install the prerequisite software.

```bash
bash bin/setup.sh
```

Then you must exit the shell and start a new one for the Python virtual environment to be activated.

```bash
exit
```

## Tasks

- **Continuous Integration (GitHub Actions):** `.github/workflows/workflow.yml` runs dependency installation, `Lint with flake8`, and `Run unit tests with nose` on every push and pull request to `main`.
- **Continuous Delivery (Tekton / OpenShift Pipelines):** `.tekton/tasks.yml`, `.tekton/pvc.yml`, and `.tekton/pipeline.yml` define the `cleanup` and `nose` tasks and the `cd-pipeline` to lint, test, build with `buildah`, and deploy to OpenShift.

## License

Licensed under the Apache License. See [LICENSE](/LICENSE)

## Author

Skills Network / prajwalpatil26
