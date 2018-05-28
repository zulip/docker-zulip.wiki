# Env Vars

## Database aka DB
* `DB_HOST`
    * Default: `127.0.0.1`
    * Description: Database server address
* `DB_HOST_PORT`
    * Default: `127.0.0.1`
    * Description: Database server port
* `DB_USER`
    * Default: `127.0.0.1`
    * Description: Database user
* `DB_PASS`
    * Default: `zulip`
    * Description: Database user password
* `DB_PASSWORD`
    * **DEPRECATED**
    * See DB_PASS
* `DB_NAME`
    * Default: `zulip`
    * Description: Database name for Zulip to use

## RabbitMQ
* `SETTING_RABBITMQ_HOST`
    * Default: `127.0.0.1`
    * Description: RabbitMQ server address
* `SECRETS_rabbitmq_password`
    * Description: RabbitMQ server user password
* `SETTING_RABBITMQ_USERNAME`
    * Default: `zulip`
    * Description: Rabbitmq username
* `SETTING_RABBITMQ_PASSWORD`
    * Default: `zulip`
    * Description: Rabbitmq user password

## Redis
* `SETTING_RATE_LIMITING`
    * Default: "True"
    * Value: "True" or "False"
    * Description: Activate Redis rate limiting for Zulip
* `SETTING_REDIS_HOST`
    * Default: `127.0.0.1`
    * Description: Redis server address
* `SETTING_REDIS_PORT`
    * Default: `6379`
    * Description: Redis server port

## Memcached
* `SETTING_MEMCACHED_LOCATION`
    * Default: `127.0.0.1:11211`
    * Description: Memcached server address

## Zulip Settings
* `SETTING_*`
    * Default: `""`
    * Value: Everything you want, as long as Zulip uses the var, go ahead :grinning:
    * Description: Zulip settings overwride/creation
* `ZULIP_CUSTOM_SETTINGS`
    * Default: `""`
    * Value: Specify multiple custom settings with **linebreaks**/multiline
    * Description: Zulip custom settings string

## Zulip Authentication Backends
* `ZULIP_AUTH_BACKENDS`
    * Default: `EmailAuthBackend`
    * Value: `EmailAuthBackend`, `ZulipRemoteUserBackend`, `GoogleMobileOauth2Backend`, `ZulipLDAPAuthBackend`
    * Description: A **comma seperated list** with Zulip authentication backends

## Zulip Secrets
* `SECRETS_*`
    * Default: `""`
    * Value: `email_password`, `rabbitmq_password`, `s3_key`, `s3_secret_key`, `android_gcm_api_key`, `google_oauth2_client_secret`, `dropbox_app_key`, `mailchimp_api_key`, `mandrill_api_key`, `twitter_consumer_key`, `twitter_consumer_secret`, `twitter_access_token_key`, `twitter_access_token_secret`

## Zulip User Creation
* `ZULIP_USER_FULLNAME`
    * Default: `Zulip Docker by Galexrt`
    * Description: First Zulip full name
* `ZULIP_USER_DOMAIN`
    * Default: `127.0.0.1`
    * Description: First Zulip user domain
* `ZULIP_USER_EMAIL`
    * Default: ``
    * Description: First Zulip user email address
* `ZULIP_USER_PASSWORD`
    * **DEPRECATED**
    * Default: `zulip`
    * Description: First Zulip user password
* `ZULIP_USER_PASS`
    * Default: `zulip`
    * Description: First Zulip user password

## Certificate generation
* `SSL_CERTIFICATE_GENERATION`
    * Default: "self-signed"
    * Value: "self-signed" or "certbot"
    * Description: How to auto generate certificates for Zulip(/nginx)

