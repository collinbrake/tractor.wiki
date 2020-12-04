# Development Guide

A short guide if you wish to contribute to the project. Development is currently supported on Ubuntu 18.04.

## Pre-requirements

First install docker and docker-compose by following the steps in docker's documentation 
* https://docs.docker.com/engine/install/ubuntu/
* https://docs.docker.com/compose/install/

Next, install some basic development tools so you can clone and use git and githooks on your workstation

```bash
sudo apt-get update && sudo apt-get install -y \
  curl \
  build-essential \
  git \
  python3 \
  python3-dev \
  python3-pip
```

## Fork the Code

Navigate to our github repository at [https://github.com/farm-ng/tractor](https://github.com/farm-ng/tractor).

Click the Fork button at the top right hand corner of the page. See this [tutorial](https://help.github.com/en/github/getting-started-with-github/fork-a-repo#fork-an-example-repository) for how to fork a repository.


Navigate to your fork of the tractor project and grab the clone url. Open up a terminal and clone the repository
```bash
git clone --recursive git@github.com:USERNAME/tractor ~/tractor
```

Setup an upstream remote in your local clone of the project, so you can easily stay in sync with ``farm-ng/tractor``.  See the [github guide for staying in sync](https://help.github.com/en/github/getting-started-with-github/fork-a-repo#keep-your-fork-synced).
```
cd ~/tractor
git remote add upstream https://github.com/farm-ng/tractor
git fetch upstream
```

Setup the local githooks which prevent you from committing whitespace or improperly formatted python files:
```
cd ~/tractor
pip3 install -r requirements-dev.txt
pre-commit install
```

## git fork flow
We're using the fork model for collaboration. To start work on a feature request or bug fix, create a new branch based on the HEAD of upstream master
```
git fetch upstream
git checkout -b my-new-feature upstream/master
```

Work on your feature until you think it's ready for some feedback.  Push it up to your fork and make a pull request of your branch into farm-ng/tractor master.

To push your code:
```
git push origin HEAD
```

Once your code is reviewed and ready for merging into upstream, a maintainer will merge your branch into master as a squash merge commit, so intermediate changes in your pull request will be compressed into a single commit with only the final difference into the head of master.

## General development workflow
- From the root of the repository, run `make`.

## Frontend development workflow
- `systemctl stop tractor-webservices`
- Edit endpoints in frontend code to point to `<robot-ip>:8081/<path>`
- Start webpack-dev-server (with support for remote clients)
  - `cd app/frontend && yarn dev-start-remote`
- `./env.sh && cd go/webrtc && PORT=8081 go run cmd/proxy-server/main.go`
