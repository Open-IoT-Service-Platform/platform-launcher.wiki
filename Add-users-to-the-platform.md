There are three methods to add users to a platform:
* GUI based: Sign up
* GUI based: Invite users to an account
* Docker: Invoke admin tool in Dashboard container

# Sign up
If the [SMTP](SMTP) service is enabled, everyone can register to the service on the main page. An email will be sent and has to be confirmed by the owner of the address.
# Invite users to an account
With [SMTP](SMTP) service enabled, account admins can invite additional users. To do this, the admin has to navigate to the Account page (e.g. by selecting _Account_ in the side menu) and then select the _Users_ tab. An email will be sent and has to be confirmed by the owner of the address.
# Invoke admin tool
This command can be executed in the _Dasboard_ container as follows:

`docker exec -it <container-name> node /app/admin addUser <email> <password> <role>`

* **<container-name>** is the name of dashboard container, e.g. _platformlauncher_dashboard_1_
* **<email>** the email address of the user
* **<password>** the password for the user
* **<role>** can be _admin_ and _user_
