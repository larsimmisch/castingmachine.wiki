# Installation

- https://www.elastic.co/guide/en/kibana/current/setup.html

# SSL - SearchGuard

- https://github.com/floragunncom/search-guard

Convert letsencrypt certificates:

- https://community.letsencrypt.org/t/how-to-use-the-certificate-for-tomcat/3677/2

```
openssl pkcs12 -export -in /etc/letsencrypt/live/cm.ibp.de/fullchain.pem -inkey /etc/letsencrypt/live/cm.ibp.de/privkey.pem -out fullchain_and_key.p12 -name es

keytool -importkeystore -deststorepass geheim -destkeypass geheim -destkeystore keystore.jks -srckeystore fullchain_and_key.p12 -srcstoretype PKCS12 -srcstorepass geheim -alias es
```

# Testing

Importing csv into logstash:

- https://kevinkirsche.com/2014/08/25/using-logstash-to-import-csv-files-into-elasticsearch/