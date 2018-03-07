In order for the user sign-up system to work via the web-based dashboard an SMTP service has to be configured in the `setup-environment.sh` file.

Here is an example:

```
"smtp": [
  {
    "credentials": {
      "host": "auth.smtp.1and1.co.uk",
      "port": "587",
      "protocol": "smtp",
      "username": "postmaster@myaccount.com",
      "password": "mypassword"
    },
    "label": "smtp",
    "name": "mysmtp"
  }
]
```
You need to populate the following fields with the information provided by your SMTP provider:

**host:** The SMTP server address (e.g. smtp.gmail.com)

**port:** The SMTP server port to use (e.g. 465)

**protocol:** Should be **'smtp'** for TLS or insecure connections or **'smtps'** for SSL connections

**username:** The username to use when authenticating with the SMTP server

**password:** The password to use when authenticating with the SMTP server