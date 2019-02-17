## Let's Encrypt / Certbot
**[Let's Encrypt](https://en.wikipedia.org/wiki/Let%27s_Encrypt)** is an certificate authority that provides free-of-charge **[TLS/SSL](https://github.com/Fourdee/DietPi/wiki/TLS-SSL)** certificates to enable encrypted access to your server, e.g. to your webserver or web application via **[HTTPS](https://github.com/Fourdee/DietPi/wiki/HTTPS)**.

### Implementation
The official client to do to the required authentication procedure and generate your certificate and key pair is **[Certbot](https://certbot.eff.org/)**. It is natively integrated into Debians software repository:
- Debian APT package: https://packages.debian.org/stretch/certbot
- Debian man page: https://manpages.debian.org/stretch/certbot/certbot.1.en.html

**DietPi** offers to install Certbot via **DietPi-Software** as well as receiving and installing the certificate to certain webservers and web applications via: **DietPi-LetsEncrypt**

DietPi-LetsEncrypt currently supports the following webservers and web applications:
- **Apache**
- **Nginx**
- **Lighttpd**
- **Minio** S3 capable object server

Of course the received key pair/certificate can be implemented manually into any other application that supports TLS or HTTPS.