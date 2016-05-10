# Installation

- https://www.elastic.co/guide/en/kibana/current/setup.html

# SSL - SearchGuard

- https://github.com/floragunncom/search-guard

Convert letsencrypt certificates:

- https://community.letsencrypt.org/t/how-to-use-the-certificate-for-tomcat/3677/2

`openssl pkcs12 -export -in cert.pem -inkey privkey.pem -out cert_and_key.p12 -name es -CAfile chain.pem -caname root`

# Testing

Importing csv into logstash:

- https://kevinkirsche.com/2014/08/25/using-logstash-to-import-csv-files-into-elasticsearch/