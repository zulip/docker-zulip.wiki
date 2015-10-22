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
* `RABBITMQ_HOST`
    * Default: `127.0.0.1`
    * Description: Rabbitmq server address
* `RABBITMQ_USERNAME`
    * Default: `zulip`
    * Description: Rabbitmq username
* `RABBITMQ_PASSWORD`
    * **DEPRECATED**
    * Default: `zulip`
    * Description: Rabbitmq user password
* `RABBITMQ_PASS`
    * Default: `zulip`
    * Description: Rabbitmq user password

## Redis
* `REDIS_RATE_LIMITING`
    * Default: "True"
    * Value: "True" or "False"
    * Description: Activate Redis rate limiting for Zulip
* `REDIS_HOST`
    * Default: `127.0.0.1`
    * Description: Redis server address
* `REDIS_HOST_PORT`
    * Default: `6379`
    * Description: Redis server port

## Memcached
* `MEMCACHED_HOST`
    * Default: `127.0.0.1`
    * Description: Memcached server address
* `MEMCACHED_HOST_PORT`
    * Default: `11211`
    * Description: Memcached server port
* `MEMCACHED_TIMEOUT`
    * Default: `3600`
    * Value: Timeout in seconds
    * Description: Memcached connection timeout

## Zulip Settings
* `ZULIP_SETTINGS_*`
    * Default: `""`
    * Value: Everything you want, as long as Zulip uses the var, go ahead :grinning:
    * Description: Zulip settings overwride/creation
* `ZULIP_CUSTOM_SETTINGS`
    * Default: `""`
    * Value: Specify multiple custom settings with **linebreaks**
    * Description: Zulip custom settings

## Zulip Authentication Backends
* `ZULIP_AUTH_BACKENDS`
    * Default: `EmailAuthBackend`
    * Value: `EmailAuthBackend`, `ZulipRemoteUserBackend`, `GoogleMobileOauth2Backend`, `ZulipLDAPAuthBackend`
    * Description: A **comma seperated list** with Zulip authentication backends

## Zulip Secrets
* `ZULIP_SECRETS_*`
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
* `ZULIP_AUTO_GENERATE_CERTS`
    * Default: "True"
    * Value: "True" or "False"
    * Description: Auto generate certificates for Zulip(/nginx)
* `ZULIP_CERTIFICATE_SUBJ`
    * Default: `""`
    * Value: A valid OpenSSL subject string
    * Description: OpenSSL subject string
* `ZULIP_CERTIFICATE_C`
    * Default: `US`
    * Value: A valid OpenSSL C (Country) string
    * Description: OpenSSL country string
* `ZULIP_CERTIFICATE_ST`
    * Default: `Denial`
    * Value: A valid OpenSSL State (Country) string
    * Description: OpenSSL state string
* `ZULIP_CERTIFICATE_L`
    * Default: `Springfield`
    * Value: A valid OpenSSL L (Country) string
    * Description: OpenSSL location(?) string
* `ZULIP_CERTIFICATE_O`
    * Default: `Dis`
    * Value: A valid OpenSSL O (Country) string
    * Description: OpenSSL oragnization string
* `ZULIP_CERTIFICATE_CN`
    * Default: ``, but if set uses `ZULIP_SETTINGS_EXTERNAL_HOST`
    * Value: A valid OpenSSL CN
    * Description: OpenSSL common name (for example: zulip.example.com)

## Camo (Currently not _actively_ used)
* `CAMO_KEY`
    * Default: `""`
    * Value: Camo key
    * Description: Camo key (automatically set(I'm not sure if it is..))
* `CAMO_URI`
    * Default: `""`
    * Value: A valid camo https URI
    * Description: Camo server URI