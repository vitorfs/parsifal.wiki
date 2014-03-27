cd /opt/venv/parsifal/

source /opt/venv/bin/activate

sudo service nginx start

/opt/venv/bin/gunicorn -c /opt/venv/gunicorn_config.py parsifal.wsgi


/etc/nginx/sites-available/parsifal

/opt/venv/gunicorn_config.py