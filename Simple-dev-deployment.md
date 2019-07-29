# DO NOT USE THIS IN PRODUCTION!

## Note: this no longer works, since fulltext search was added - which depends on PostgreSQL


1. First create a Python virtual env:

	   virtualenv env -ppython3
       source env/bin/activate

2. Install deps:

       pip3 install -r requirements.txt

3. Copy config.example.cfg to config.cfg
4. Fill SECRET_KEY and WTF_CSRF_SECRET_KEY in with a random string
5. Make a Github OAuth Client at <https://github.com/settings/developers>:
    1. Homepage URL - `http://localhost:5000/`
	2. Authorization callback URL - `http://localhost:5000/user/github/callback/`
6. Put client id and client secret in GITHUB_CLIENT_ID and GITHUB_CLIENT_SECRET
7. Setup the database: python3 setup.py  
   Optionally include test data: python3 setup.py -t
8. Run the server 

       ./rundebug.py

9. Then view in your web browser: http://localhost:5000/
9. Also start a celery worker:

       FLASK_CONFIG=../config.cfg celery -A app.tasks.celery worker