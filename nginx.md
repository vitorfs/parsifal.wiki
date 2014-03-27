server {
  listen 80;
  #listen 443 default ssl;

  #ssl on;
  #ssl_certificate /etc/ssl/certs/ssl-bundle.crt;
  #ssl_certificate_key /etc/ssl/private/parsifal.key;
  #ssl_protocols SSLv3 TLSv1;
  #ssl_ciphers ALL:!aNULL:!ADH:!eNULL:!LOW:!EXP:RC4+RSA:+HIGH:+MEDIUM;

  server_name parsif.al;

  access_log /var/log/nginx/access.log;
  error_log /var/log/nginx/error.log;

  location /static/ {
    alias /opt/venv/static/;
  }

  location /media/ {
    alias /opt/venv/media/;
  }

  location / {
    proxy_pass http://127.0.0.1:8001;
    proxy_set_header X-Forwarded-Host $server_name;
    proxy_set_header X-Real-IP $remote_addr;
    add_header P3P 'CP="ALL DSP COR PSAa PSDa OUR NOR ONL UNI COM NAV"';
  }
}