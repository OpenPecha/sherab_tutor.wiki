## Welcome to the sherab_tutor wiki! 

Tutor is a tool that makes it easy to install, manage, and update Open edX. Instead of dealing with complex setups, Tutor packages everything into Docker containers, so you can run Open edX with simple commands.

It helps with:
* Easy installation – No need to configure everything manually
* Fast updates – Quickly upgrade to new Open edX versions
* Scaling – Works well for small and large deployments
* Reliability – Used by many organizations worldwide

## Tutor = Open edX + Docker 
Tutor makes installing and running Open edX super easy by using Docker containers. Instead of manually setting up everything (databases, dependencies, and services), Tutor packages Open edX into ready-to-use Docker images.

## Tutor makes Open edX deployment easier
1. Easy Configuration
* All settings (domains, passwords, features) are in one file: config.yml
* Edit one file to make changes instead of modifying multiple config files
* Easily back up or replicate your setup

2. Uses Docker for Clean & Stable Setup
* Each service (database, LMS, CMS, etc.) runs in its own Docker container
* No need to manually install dependencies (MongoDB, Python, etc.)
* Ensures the same setup works across different servers (dev, staging, prod)

3. Simple Commands for Management

* `tutor local launch` - Starts Open edX
* `tutor dev launch` - for local development installations
* `tutor local stop` - Stops Open edX
* `tutor local upgrade` - Upgrades Open edX

## Installation via pip: Tutor Components and Docker Integration
* Tutor is a Python package available on PyPI
* Installing Tutor does NOT install Open edX directly – it installs a tool that manages Open edX
* Tutor’s job: Generate config files & run Open edX inside Docker containers

**1. Command to install:**

`pip install tutor`
or

`pip install "tutor[full]"`
(The [full] version includes extra plugins like Micro-Frontends & Analytics)

**2. What Happens When You Install Tutor?**

* Installs the Tutor CLI tool (a command-line interface for managing Open edX)
* Includes Python libraries:

    * Click (for CLI commands)
    * Jinja2 (for templates)
    * PyYAML (for config files)
* Adds templates for Docker Compose & Open edX settings

**3. Tutor Uses Docker for Everything**
* Tutor does NOT install databases (MySQL, MongoDB, etc.) on your system
* Instead, all Open edX services run inside Docker containers
* Docker keeps everything isolated, clean, and easy to upgrade

**4. How Tutor Uses Docker**
* Tutor generates Docker configuration files (docker-compose.yml)
* Runs Open edX inside containers instead of installing it on your system
* Simplifies commands (so you don’t have to write long Docker commands manually)

**5. Setting Up & Running Open edX with Tutor**

- Configure Open edX settings

`tutor config save --interactive`
(This creates a config.yml file for your setup)

- Pull the latest Open edX Docker images

`tutor local dc pull`
(This downloads the necessary images from Docker Hub)

- Start Open edX

`tutor local start`
(This launches all Open edX services in Docker containers)

**6. Upgrading Open edX with Tutor**

* Since Open edX runs in containers, upgrading is easy!
* Just pull the latest images & run the upgrade command

`tutor local upgrade`