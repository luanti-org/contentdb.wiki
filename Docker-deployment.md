Docker is the recommended way to develop and deploy ContentDB. This will be updated in the future to suit both usecases.


1. Install `docker` and `docker-compose`.
   
       sudo apt install docker-ce docker-compose

2. Copy `config.example.cfg` to `config.cfg`.
3. Make a Github OAuth Client at <https://github.com/settings/developers>:
	1. Homepage URL - `http://localhost:5123/`
	2. Authorization callback URL - `http://localhost:5123/user/github/callback/`
4. Put client id and client secret in `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` in config.cfg.
5. Create config.env:

       POSTGRES_USER=contentdb
       POSTGRES_PASSWORD=password
       POSTGRES_DB=contentdb
       FLASK_CONFIG=../config.cfg

6. Fill out `config.cfg`
    1. Set `SERVER_NAME` to "localhost:5123" if you will be connecting locally, ie: for development
    2. Set `SQLALCHEMY_DATABASE_URI` = "postgres://contentdb:password@db:5432/contentdb"
    3. Set `CELERY_BROKER_URL='redis://redis:6379'` and `CELERY_RESULT_BACKEND='redis://redis:6379'`
    4. Optionally, set the MAIL settings.

7. Start docker images:

       docker-compose up -d --build

8. Login and setup database:
    1. `docker exec -it contentdb_app_1 /bin/bash`
    2. `cd /home/cdb`
    4. `FLASK_CONFIG=../config.cfg FLASK_APP=app/__init__.py flask db upgrade`
    5. Optionally, fill in initial data: `python setup.py -o`

9. View at <http://localhost:5123>.

 