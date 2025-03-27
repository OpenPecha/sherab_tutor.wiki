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

# Launching Open edX with Tutor: Process & Container Management

## 1. Configuration & Initialization
- If not configured, `tutor local launch` prompts for LMS/CMS domains, email, language, and HTTPS settings.
- Saves settings in `config.yml` and generates environment files (`~/.local/share/tutor/env`) in ubuntu and in (`~/Library/Application Support/tutor/env`) in macOS
- Downloads required Docker images for Open edX services.

## 2. Starting Docker Containers (`tutor local start`)
Tutor launches multiple Docker containers, including:

- **MySQL Container**: Stores relational data (users, courses, enrollments).
- **MongoDB Container**: Stores some Open edX data (older versions).
- **Caddy (Proxy) Container**: Routes requests to LMS/CMS and manages HTTPS.
- **LMS Container**: Runs the Open edX Learning Management System.
- **CMS (Studio) Container**: Handles course authoring.
- **Celery Workers**: Executes background tasks (emails, grading, etc.).
- **Message Broker (RabbitMQ/Redis)**: Manages task queues for Celery.
- **Cache (Redis/Memcached)**: Caches data for performance.
- **Search Engine (Elasticsearch/OpenSearch/MeiliSearch)**: Enables content search.
- **SMTP (Optional)**: Handles email notifications (or logs them if not configured).

Additional services like e-commerce and analytics require plugins.

## 3. Initialization (`tutor local do init`)
- Runs database migrations, seeds data, and creates initial user accounts.
- Must be executed after the first startup.

## 4. Ongoing Management
- **Check Status**: `tutor local status`
- **Stop Containers**: `tutor local stop`
- **Restart Containers**: `tutor local restart`
- **View Logs**: `tutor local logs` (or `tutor local logs <service>`)
- **Run Django Commands**: `tutor local run lms ./manage.py <command>`

Tutor simplifies Open edX deployment by managing all services as Docker containers, making scaling, migration, and maintenance easier.

# Tutor Plugins and Customizations

**Overview**  
Tutor’s plugin system lets you extend or modify Open edX functionality without changing the core code. Plugins can be as simple as a single Python file or a full Python package installed via pip.

**How It Works**  
- **Hook-Based Integration:**  
  Plugins register functions at specific hook points (in Dockerfiles, configuration files, etc.) to inject or modify settings.
- **Isolation and Portability:**  
  Customizations remain separate from Tutor’s core. When you upgrade Tutor, the plugins are re-applied automatically.
- **Common Use Cases:**  
  - Adding extra Python packages (e.g., custom XBlocks)  
  - Changing LMS settings (e.g., disabling public account registration)  
  - Adding new Docker services or extending Docker Compose files  
  - Custom theming (e.g., applying a community-provided theme)

**Usage**  
- **Listing Plugins:**  
  Run `tutor plugins list` to see available plugins.
- **Enabling Plugins:**  
  Use `tutor plugins enable <plugin-name>` to enable a plugin.
- **Applying Changes:**  
  After enabling, run `tutor local start` or `tutor local rebuild` to apply the changes.

**Benefits**  
- **Upgrade Safe:** Your customizations persist through upgrades without manual rework.
- **Modular and Shareable:** Plugins are easily distributed and can be enabled or disabled as needed.