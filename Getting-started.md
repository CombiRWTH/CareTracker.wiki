


To use the software webapp locally, we provide different modes of operation, which are listed [here](#modes-of-operation). Additionally the webapp requires certain environment variables.

# Environment Variables


This django project requires multiple environment variables. These variables should be set in an `.env` file. You can choose to use the default SQLite database for development by removing the `DB_HOST` variable.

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
```

# Modes of Operation

1. We provide an `docker-compose.yml`, which runs a Postgres database and also runs the Django app in a container. This is the **recommended** way for working on that project. All changes are mapped into the container via a volume mount. The provided Dockerfile also creates a superuser automatically and handles existing migrations.
2. You can also only run the Postgres Database in a standalone container and run the Django app locally. Please adapt your `.env` file accordingly (set the `DB_HOST` and other parameters). After that refer to the setup in the [Running Django locally section](#running-django-locally). 
3. You can run the Django app locally with an SQLite database. Therefore, remove the `DB_HOST` variable from your `.env` file and follow the steps in the [Running Django locally section](#running-django-locally).

## Running Docker
If you want to use the provided `docker-compose.yml`, please follow this section.

Before running the following commands, install [Docker](https://www.docker.com/).
Also create the .env file (see Section [Environment Variables](#environment-variables) for required fields).

```shell
docker compose build
docker compose up
```

## Running Django locally


### Prerequisites
Please install Python, we recommend version `3.12`.

#### Install packages

We recommend using a virtual environment to manage the packages. 

Create a virtual environment with:

```shell
python -m venv /path/to/new/virtual/environment
```

IDEs like PyCharm also offer built in management for venv.

If you run into errors, please refer to the [venv documentation](https://docs.python.org/3/library/venv.html).

After activating your virtual environment, please run the following command from the project root to install the required packages.

```shell
pip install -r requirements.txt
```

### Running the Django application

To run the Django project locally please execute the following commands. Please activate your virtual environment if you are using one.

```shell
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

### Creating a superuser if needed

To access the admin page under `http://localhost:8000/admin` you have to create an admin user:

```shell
python manage.py createsuperuser
```

### Loading example data

The example data is loaded with the following command. Please make sure that your database is running and you are in the correct venv.

```shell
python manage.py loaddata "./example_data/all_data.json"
```


# Linting

We use flake for linting. Run it with

```shell
flake8 .
```

Flake will also run on the pipeline if you push your code to GitHub.

If you use a virtual environment, run `flake8` from the `Scripts` folder in the `venv` folder.


