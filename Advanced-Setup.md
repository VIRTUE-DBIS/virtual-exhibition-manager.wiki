# Advanced Setup

This page documents optional setup procedures for additional functionality.

## HTTPS

VREM natively supports communication via HTTPS. Enabling secure connections can be required in order for modern browsers to use Cross-Origin Resource Sharing. To enable HTTPS, VREM requires a [Java KeyStore](https://en.wikipedia.org/wiki/Java_KeyStore) with the certificates to be used, which has to be specified via the [configuration](https://github.com/dres-dev/DRES/wiki/Setup-Guide#backend-configuration) file. The following shows an example on how to generate such a KeyStore file using a certificate from [Let's Encrypt](https://letsencrypt.org/) obtained using [certbot](https://certbot.eff.org/). The following example assumes that the user has root privileges.

```bash
certbot certonly --standalone --preferred-challenges http -d <domain>
cat /etc/letsencrypt/live/<domain>/*.pem > fullchain.pem
openssl pkcs12 -export -out fullchain.pkcs12 -in fullchain.pem
keytool -genkey -keyalg RSA -alias sfdcsec -keystore keystore.jks
keytool -delete -alias sfdcsec -keystore keystore.jks
keytool -v -importkeystore -srckeystore fullchain.pkcs12 -destkeystore keystore.jks -deststoretype JKS

```

Alternatively, you can self-sign a certificate using the following steps:

```bash
openssl req -newkey rsa:2048 -x509 -keyout cakey.pem -out cacert.pem -days 3650 
openssl pkcs12 -export -in cacert.pem -inkey cakey.pem -out identity.p12 -name "mykey"
keytool -importkeystore -destkeystore keystore.jds -deststorepass password -srckeystore identity.p12 -srcstoretype PKCS12 -srcstorepass password
```
using the same password along the way, you now have a `keystore.jks` file you can use