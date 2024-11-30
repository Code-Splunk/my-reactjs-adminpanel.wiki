Here’s a document outlining the flow for setting up your Laravel application with Docker, along with additional steps for integration with GitHub and JIRA. This flow ensures that the application can be containerized, used by other developers, and eventually converted to a SaaS model.

Document: Laravel Application Containerization with Docker

1. Objective
The goal is to containerize a Laravel application using Docker and Docker Compose, so that it can be easily downloaded, set up, and used by any developer or user in the future. This setup will include:
Codebase for the Laravel application.
Database (e.g., MySQL) running in a Docker container.
Docker environment fully configured for ease of use and onboarding.
Integration with GitHub for version control.
Integration with JIRA for task and project tracking.
Future readiness for converting the frontend from Laravel Blade to React.js.

2. Pre-Setup Checklist
Before starting the Docker setup, ensure the following are in place:
Laravel Application is already pushed to a GitHub repository.
JIRA Board is configured for task management and tracking.
Laragon Development Environment is being used for local development on Windows.
Docker is installed on your machine.

3. Dockerization Steps
Step 1: Dockerfile for Laravel Application
Create a Dockerfile to define the environment for the Laravel application.
Dockerfile:
# Use official PHP image with Apache
FROM php:8.1-apache

# Install system dependencies
RUN apt-get update && apt-get install -y libpng-dev libjpeg-dev libfreetype6-dev zip git && \
    docker-php-ext-configure gd --with-freetype --with-jpeg && \
    docker-php-ext-install gd pdo pdo_mysql

# Enable Apache mod_rewrite for Laravel
RUN a2enmod rewrite

# Set working directory
WORKDIR /var/www/html

# Copy the Laravel application into the container
COPY . .

# Install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Install PHP dependencies
RUN composer install

# Expose the port Apache is listening on
EXPOSE 80

# Start Apache in the foreground
CMD ["apache2-foreground"]


Step 2: Docker Compose Setup
We will use docker-compose to orchestrate the containers for the application and database.
docker-compose.yml:
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: laravel-app
    ports:
      - "8080:80"
    volumes:
      - .:/var/www/html
    networks:
      - app-network
    environment:
      - DB_HOST=db
      - DB_DATABASE=laravel
      - DB_USERNAME=root
      - DB_PASSWORD=root

  db:
    image: mysql:5.7
    container_name: laravel-db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: laravel
    ports:
      - "3306:3306"
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  db-data:
    driver: local

This docker-compose.yml file:
Defines two services: app (Laravel application) and db (MySQL database).
Maps ports (8080 for the Laravel app and 3306 for MySQL).
Uses named volumes for persistent database data (db-data).
Connects both containers to the same network (app-network).

Step 3: Environment Variables Setup
Ensure that the .env file in your Laravel project contains the following configurations for database connection:
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=root

This setup ensures the Laravel application can connect to the MySQL container.

Step 4: Database Initialization (Optional)
You may want to run the database migrations and seed data automatically when setting up the containers for the first time. To do this, you can define a script or use docker-compose exec commands.
Example setup:
docker-compose exec app php artisan migrate --seed


Step 5: Build and Run Docker Containers
Run the following commands to build and start the containers:
Build Docker images:

 docker-compose build


Start containers:

 docker-compose up -d


Access the Laravel application in the browser at http://localhost:8080.



4. Integration with GitHub
Clone the Repository:
Ensure the Laravel project is pushed to a GitHub repository.
Clone the repository on the local machine to start working with Docker.
Git Workflow:
Developers should use git pull to fetch the latest code.
For committing changes, follow the Git flow in your team’s preferred method (e.g., feature branches, pull requests).

5. Integration with JIRA
Link GitHub Commits to JIRA Issues:
Ensure commit messages are linked to JIRA tickets by including JIRA issue IDs in commit messages (e.g., JIRA-123: Fixed bug in user registration).
Track Tasks in JIRA:
Add tasks related to Docker setup and application configuration.
Ensure task assignments, due dates, and priorities are tracked.

6. Fresh Installation
For new developers or users:
Clone the GitHub repository.
Install Docker and Docker Compose.
Run the following commands to set up the application:
 docker-compose build
docker-compose up -d
docker-compose exec app php artisan migrate --seed


This will download the necessary Docker images, create containers, and set up the database.

7. Conclusion
Once this Docker setup is complete, the application will be:
Fully containerized, including the Laravel application and the MySQL database.
Portable, allowing any developer or user to easily set it up on their local machine by simply downloading Docker and running the appropriate commands.
Integrated with GitHub for version control and JIRA for project/task tracking.
This Docker environment will lay the foundation for future development, including the conversion from Blade templating to React.js, and scaling the application into a SaaS-based model.

Let me know if you need any further details or if you'd like to proceed with setting up this Docker environment!

