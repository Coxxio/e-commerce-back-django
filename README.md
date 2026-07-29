## Installation

### Clone the repository
Clone with SSH
```bash
git clone git@github.com:Coxxio/e-commerce-back-django.git
```
Or Clone with HTTPS
```bash
git clone https://github.com/Coxxio/e-commerce-back-django.git
```

### Configure the .env file

Copy the .env.example file as .env in the root directory and configure the following variables:

```bash
DB_NAME=
DB_TEST=
DB_USER=
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=5432

JWT=5
JWT_REFRESH=30

DJANGO_SETTINGS_MODULE=src.settings.dev
SECRET_KEY=django-insecure-_l67gkupnfr_79_tmq&wro_s*o0kyzrhh%g+^vv@
```

### Docker (recommended)

```bash
docker compose up -d
```

### Manual setup

#### Install dependencies
```bash
pip install -r requirements.txt
```

#### Create the database
- Install PostgreSQL
- Create your user

#### Getting started
```bash
python manage.py migrate
python manage.py LoadSeeds
```

#### Initializing project
```bash
python manage.py runserver
```

#### Run Tests
```bash
python manage.py test
```
