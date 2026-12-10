# Jenkins Hello

A minimal Python project that prints a greeting. It can be run locally or used
as a simple command in a Jenkins build.

## Requirements

- Python 3

## Run locally

From the repository folder, run:

```powershell
python .\hello.py
```

Expected output:

```text
Hello from Jenkins + GitHub Auto Build! v1
```

If `python` is not available on Windows, try:

```powershell
py -3 .\hello.py
```

## Jenkins

Configure a Jenkins job to check out this repository, then run `python hello.py`
as a build step. Python 3 must be installed and available on the Jenkins agent.

This repository does not currently include a `Jenkinsfile` or configure a
GitHub webhook. Those need to be set up in Jenkins/GitHub to trigger builds
automatically when changes are pushed.
