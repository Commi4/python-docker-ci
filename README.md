# python-docker-ci

![CI](https://github.com/Commi4/python-docker-ci/actions/workflows/ci.yml/badge.svg)

A small learning project: a Python app in a Docker container, checked, built and published by a GitHub Actions pipeline (CI/CD).

> **Status:** learning / demo project. `main.py` is a placeholder "parser": it only prints a counter. The goal of the project is the pipeline, not the parser.

## What is in this repository

| File | What it does |
|------|--------------|
| `main.py` | Placeholder app. Prints a start message, then a numbered message every 3 seconds in an endless loop. |
| `Dockerfile` | Describes the image: Python base image, copy `main.py` into `/app`, run `python main.py`. |
| `.github/workflows/ci.yml` | The GitHub Actions pipeline: check the code, build the image, push it to Docker Hub. |

## How the pipeline works

The pipeline runs on every `git push`:

1. **Checkout** – download the repository code to the runner (a temporary Ubuntu machine).
2. **Check Python syntax** – `python3 -m py_compile main.py`. If there is a syntax error, the pipeline stops here and nothing is published. *(CI)*
3. **Log in to Docker Hub** – the username and token come from GitHub repository secrets, not from the code. *(CD)*
4. **Build and push** – build the image and push it to Docker Hub as `<dockerhub-user>/python-parser:latest`. *(CD)*

### Proof that it works

Pull request #1 ("Test broken python syntax") has a commit with a deliberate syntax error. The pipeline failed (red) for that commit. After the fix, the pipeline passed (green) and the pull request was merged.

## Run locally

```bash
docker build -t python-parser .
docker run --rm python-parser
```

Press `Ctrl+C` to stop.

## Run the published image

```bash
docker run --rm <dockerhub-user>/python-parser:latest
```

## Use it in your own account

1. Fork or clone this repository.
2. Create an access token in Docker Hub.
3. In GitHub open *Settings → Secrets and variables → Actions* and add two secrets: `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`.
4. Push a commit and watch the *Actions* tab.

## Known limitations and next steps

- The base image is `python:3.9-slim`. Python 3.9 reached end-of-life on 31 October 2025. Next step: use a supported version (3.12 or newer).
- The pipeline pushes `latest` from every branch. Next step: publish only from `main` and tag images with the commit SHA.
- The check step looks only at syntax. Next step: add real tests (pytest).
- The container runs as root and there is no `.dockerignore`. Next step: add a non-root user and a `.dockerignore` file.

## What I practised

Docker (Dockerfile, build, run), GitHub Actions (workflow, jobs, steps, secrets), Git branches and pull requests, the basic idea of CI/CD.
