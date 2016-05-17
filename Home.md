# Installation

- https://www.elastic.co/guide/en/kibana/current/setup.html

# SSL - SearchGuard

- https://github.com/floragunncom/search-guard

Convert letsencrypt certificates:

- https://community.letsencrypt.org/t/how-to-use-the-certificate-for-tomcat/3677/2

```
openssl pkcs12 -export -in /etc/letsencrypt/live/cm.ibp.de/fullchain.pem \
    -inkey /etc/letsencrypt/live/cm.ibp.de/privkey.pem \ 
    -out fullchain_and_key.p12 -name es

keytool -importkeystore -deststorepass geheim -destkeypass geheim \
    -destkeystore keystore.jks -srckeystore fullchain_and_key.p12 \
    -srcstoretype PKCS12 -srcstorepass geheim -alias es
```

# SSL proxying through nginx

```
upstream kibana_backend {
    server 127.0.0.1:5601 fail_timeout=0;
}

server {
	# SSL configuration

	listen 443 ssl default_server;
	listen [::]:443 ssl default_server;
	
        server_name cm.ibp.de;

        ssl_certificate /etc/letsencrypt/live/cm.ibp.de/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/cm.ibp.de/privkey.pem;

	root /var/www/html;

	server_name _;

	location / {
    		auth_basic "CastingMachine kibana";
    		auth_basic_user_file /etc/nginx/conf.d/kibana.htpasswd;
    		proxy_pass http://kibana_backend;
  	}
}
```

# Testing

Importing csv into logstash:

- https://kevinkirsche.com/2014/08/25/using-logstash-to-import-csv-files-into-elasticsearch/