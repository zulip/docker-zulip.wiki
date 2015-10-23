**The variables have to be prefixed with `ZULIP_SETTINGS_`** in your `docker-compose.yml`.

***

For an explanation of each environment config variable see [Env-Vars](https://github.com/Galexrt/docker-zulip/wiki/Env-Vars) Page.

There are some required configuration variables you need to set, **without them Zulip will not work**.

### **All settings for Zulip need the be prefixed with `ZULIP_SETTINGS_`**

## Required Variables
* `ZULIP_SETTINGS_EXTERNAL_HOST`
    * Example: `zulip.example.com`
    * Description: the external host zulip is reachable under
* `ZULIP_SETTINGS_ZULIP_ADMINISTRATOR`
    * Example: `admin@example.com`
    * Description: Zulip administrator email
* `ZULIP_SETTINGS_ADMIN_DOMAIN`:
    * Example: `example.com`
    * Description: Zulip admin domain (I think everybody in this domain is an admin after registering, but I'm not 100% sure)
* `ZULIP_SETTINGS_NOREPLY_EMAIL_ADDRESS`
    * Example: `noreply@example.com`
    * Description: Noreply email address
* `ZULIP_SETTINGS_DEFAULT_FROM_EMAIL`
    * Example: `Zulip <noreply@example.com>`
* `ZULIP_SETTINGS_EMAIL_HOST`
    * Example: `smtp.1und1.de`
    * Description: SMTP server
* `ZULIP_SETTINGS_EMAIL_HOST_USER`
    * Description: SMTP server username
* `ZULIP_SECRETS_email_password`
    * Description: SMTP server user password, needs to set using secrets
* `ZULIP_USER_EMAIL`
    * Description: New user email
* `ZULIP_USER_PASS`
    * Description: New user password
* `ZULIP_USER_DOMAIN`
    * Description: New user domain/realm

## Optional Variables
* `ZULIP_AUTH_BACKENDS`
    * Example: `EmailAuthBackend`
    * Description: Comma seperated list of authentication backends to use/enable
* `DB_HOST`
    * Description: Database server address
* `MEMCACHED_HOST`
    * Description: Memcached server address
* `REDIS_HOST`
    * Description: Redis server address
* `RABBITMQ_HOST`
    * Description: RabbitMQ server address