Generate RSA private key

`openssl genrsa -out server.key 4096`

Generate signing request (fill out with appropriate information when prompted)

`openssl req -new -key server.key -out server.csr`

Sign CSR with RSA key with 10 year expiration

`openssl x509 -req -days 3650 -in server.csr -signkey server.key -out ssl-bundle.crt`