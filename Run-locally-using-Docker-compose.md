## Local Testing

If you want just to run all the things locally, you can use Docker-compose which will start all containers for you. This approach is similar to [Production deployment using Dokku](https://github.com/ohld/django-telegram-bot/wiki/Production-Deployment-using-Dokku) but not recommended for production.

### Create .env file

Specify important environment variables in `.env` which should be located in root directory of repo (make sure to fork our repo and don't publish your tokens to public).

``` bash
DJANGO_DEBUG=True
TELEGRAM_TOKEN=<YOUR TELEGRAM TOKEN>
DATABASE_URL=postgres://postgres:postgres@db:5432/postgres
```

### Docker-compose

To run all services (Django, Postgres, Redis, Celery) at once:
``` bash
docker-compose up -d --build
```

Check status of the containers.
``` bash
docker ps -a
```
It should look similar to this:
<p align="left">
    <img src="https://github.com/ohld/django-telegram-bot/raw/main/.github/imgs/containers_status.png">
</p>

Try visit <a href="http://0.0.0.0:8000/tgadmin">Django-admin panel</a>.

### Enter django shell:

``` bash
docker exec -it dtb_django bash
```

### Create superuser for Django admin panel

``` bash
python manage.py createsuperuser
```

### To see logs of the container:

``` bash
docker logs -f dtb_django
```
