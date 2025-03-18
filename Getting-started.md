


To use CarePlanner locally, we provide different modes of operation, which are listed [here](#modes-of-operation). Additionally, the webapp requires certain environment variables.

# Environment Variables


This Django project requires multiple environment variables. These variables should be set in an `.env` file.

```dosini
# Admin credentials for the admin route
DJANGO_SUPERUSER_PASSWORD=password
DJANGO_SUPERUSER_USERNAME =admin
DJANGO_SUPERUSER_EMAIL=''

# Database credentials
DB_NAME=medical-staff-assessment
DB_USER=postgres
DB_PASSWORD=mypassword
DB_PORT=5432
DB_HOST=db

# Web port
WEB_PORT=8000

# Development
DEVELOPMENT_MODE=True

# API Config
# Set to False for Production
CORS_ALLOW_ALL_ORIGINS=True


# Web port
WEB_PORT=8000
NEXT_PUBLIC_API_URL=http://localhost/api
```

## Running Docker
If you want to use the provided `docker-compose.yml`, please follow this section.

Before running the following commands, install [Docker](https://www.docker.com/).
Also create the .env file (see Section [Environment Variables](#environment-variables) for required fields).

```shell
docker compose build
docker compose up
```

For more Usage instructions click [here](https://github.com/CombiRWTH/CareTracker/wiki/Usage).


