## Setup Steps:
Users can follow a straightforward setup process, including cloning the repository, creating a virtual environment, and installing dependencies.

## Docker Configuration:
For ease of deployment and development, the project is containerized using Docker. Details on Dockerfile and docker-compose.yml configurations are provided.
### **Example when running the backend .env sample.env**
**PS: Use the provided test values for project-level usernames and high-complexity level keys**
**#db details**
* SECRET_KEY= 1111 # During the project implementation, replace it with a sophisticated data hashing mechanism
* PG_DB= forum
* PG_USER= postgres
* PG_PASSWORD= postgres
* DB_HOST= db
* DB_PORT= 5432
* DB_PORT_OUT= 5432 # Check if there is a conflict with the setup on port 55432

**#pgadmin user**
* PGADMIN_EMAIL: admin@admin.com
* PGADMIN_PASSWORD: 1

**#SMTP**
* EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
* EMAIL_HOST= someuser@gmail.com
* EMAIL_PORT= 587
* EMAIL_USE_TLS= 1
* EMAIL_HOST_USER= test@test.com
* EMAIL_HOST_PASSWORD= test-password

#origin hostnames allowed to make cross-site HTTP requests
* CORS_ORIGIN_WHITELIST=
## **Example Docker commands for deploying the project**
1. docker compose build
1. docker compose up
1. docker exec -i forum-sandbox-db-1 psql -U postgres -d forum  < dump_forum.sql
* **The superuser custom admin panel in dump user = 'test@test.ua' and  password = 'test'**
* **If "dump_forum.sql" is not used, the next steps when Docker is run:**
1. docker exec -i contener-name-exemple  python manage.py makemigrations
1. docker exec -i contener-name-exemple  python manage.py migrate
*** The command 'docker-compose ps' shows currently running Docker containers.**

## Environment Variables (.env):
Users are guided to configure the project through the .env file, including settings such as database credentials, API keys, and other parameters.

### **Example when running the backend locally .env **
**PS: Use the provided test values for project-level usernames and high-complexity level keys**
* #db details
* SECRET_KEY= 1111  # During the project implementation, replace it with a sophisticated data hashing mechanism
* PG_DB= forum
* PG_USER= postgres
* PG_PASSWORD= postgres
* DB_HOST= localhost
* DB_PORT= 5432 # Check if there is a conflict with the setup on port 55432
* PGADMIN_EMAIL: admin@admin.com
* PGADMIN_PASSWORD: 1

* #SMTP
* EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
* EMAIL_HOST= someuser@gmail.com
* EMAIL_PORT= 587
* EMAIL_USE_TLS= 1
* EMAIL_HOST_USER= test@test.com
* EMAIL_HOST_PASSWORD= test-password

* #origin hostnames allowed to make cross-site HTTP requests
* CORS_ORIGIN_WHITELIST=

# locally setup
1. Crate db 
* PG_DB= forum <=> name database 'forum'
* PG_USER= postgres
* PG_PASSWORD= postgres
2. Db install 
 * psql -U postgres -d forum  < dump_forum.sql
* **The superuser custom admin panel in dump user = 'test@test.ua' and  password = 'test'**
* **If "dump_forum.sql" is not used, the next steps when Docker is run:**
python manage.py makemigrations
python manage.py migrate 
