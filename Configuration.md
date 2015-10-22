# Configuration

For an explanation of each environment config variable see [Env-Vars](Env-Vars) Page.

***
There are some required configuration variables you need to set, **without them Zulip will not work**.

## Required:
* `ZULIP_AUTH_BACKENDS_*`: Authentication Backend, Example: `EmailAuthBackend`
* `ZULIP_SETTINGS_EXTERNAL_HOST`: `example.com`
* `ZULIP_SETTINGS_ZULIP_ADMINISTRATOR`: `admin@example.com`
* `ZULIP_SETTINGS_ADMIN_DOMAIN`: Zulip admin domain`example.com`
* `ZULIP_SETTINGS_NOREPLY_EMAIL_ADDRESS`: Noreply email address, Example: `noreply@example.com`
* `ZULIP_SETTINGS_DEFAULT_FROM_EMAIL`: Example: `Zulip <noreply@example.com>`
* `ZULIP_SETTINGS_EMAIL_HOST`: Outgoing smtp server, Example: `smtp.1und1.de`
* `ZULIP_SETTINGS_EMAIL_HOST_USER`: Smtp server username
* `ZULIP_SECRETS_email_password`: Smtp server user password, needs to set using secrets
* `ZULIP_USER_EMAIL`: User email
* `ZULIP_USER_PASS`: User password
* `ZULIP_USER_DOMAIN`: User domain, should be same as used in `ZULIP_SETTINGS_ADMIN_DOMAIN` or `ZULIP_SETTINGS_EXTERNAL_HOST`

## Optional:
* `DB_HOST`: Database server address
* `MEMCACHED_HOST`: Memcached server address
* `REDIS_HOST`: Redis server address
* `RABBITMQ_HOST`: RabbitMQ server address