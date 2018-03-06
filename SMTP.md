To request accounts and invite people, an SMTP service has to be configured before the containers are started.
The configuration is done in the `setup-environment.sh` which is copied from `setup-environment.example.sh` in the initial `make` run.
An example section looks like

```"smtp": [ 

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
To use your own SMTP service, you have to fill the `host`,`port`, `protocol`, `username` and `password` field with the values retrieved from your CSP.