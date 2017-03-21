## **The environment variables have to be prefixed with `SETTING_` not `ZULIP_SETTINGS_` anymore, from version 1.3.10 on!!**

***

To manually edit the `settings.py` add the env var `LINK_SETTINGS_TO_DATA: "true"` and `MANUAL_CONFIGURATION: "true"` to your `docker-compose.yml`.

These variables will be checked, and then cause a link from the `/etc/zulip` folder to the `$DATA_DIR` to be created.

The `MANUAL_CONFIGURATION: "true"` causes the `entrypoint.sh` to not run the simple configuration script.

***

For an explanation of each environment config variable see [Env-Vars](https://github.com/Galexrt/docker-zulip/wiki/Env-Vars) Page.

There are some required configuration variables you need to set, **without them Zulip will not work**.

### **All settings for Zulip need the be prefixed with `SETTING_`**

## Required Variables
* `SETTING_EXTERNAL_HOST`
    * Example: `zulip.example.com`
    * Description: the external host zulip is reachable under
* `SETTING_ZULIP_ADMINISTRATOR`
    * Example: `admin@example.com`
    * Description: Zulip administrator email
* `SETTING_ADMIN_DOMAIN`:
    * Example: `example.com`
    * Description: Zulip admin domain (I think everybody in this domain is an admin after registering, but I'm not 100% sure)
* `SETTING_NOREPLY_EMAIL_ADDRESS`
    * Example: `noreply@example.com`
    * Description: Noreply email address
* `SETTING_DEFAULT_FROM_EMAIL`
    * Example: `Zulip <noreply@example.com>`
* `SETTING_EMAIL_HOST`
    * Example: `smtp.1und1.de`
    * Description: SMTP server
* `SETTING_EMAIL_HOST_USER`
    * Description: SMTP server username
* `SECRETS_email_password`
    * Description: SMTP server user password, needs to set using secrets
* `ZULIP_USER_EMAIL`
    * Description: New user email
* `ZULIP_USER_PASS`
    * Description: New user password
* `ZULIP_USER_DOMAIN`
    * Description: New user domain/realm
* `ZULIP_AUTH_BACKENDS`
    * Example: `EmailAuthBackend`
    * Description: Comma seperated list of authentication backends to use/enable
* `DB_HOST`
    * Description: Database server address
* `SETTING_MEMCACHED_LOCATION`
    * Description: Memcached server address
* `SETTING_REDIS_HOST`
    * Description: Redis server address
* `SETTING_RABBITMQ_HOST`
    * Description: RabbitMQ server address
* `SECRETS_rabbitmq_password`
    * Description: RabbitMQ server user password