# Env Vars

## Database aka DB
* `DB_HOST`
* `DB_HOST_PORT`
* `DB_USER`
* `DB_PASS`
* `DB_NAME`

## RabbitMQ
* `RABBITMQ_HOST`
* `RABBITMQ_USERNAME`
* `RABBITMQ_PASSWORD`

## Redis
* `REDIS_RATE_LIMITING`
* `REDIS_HOST`
* `REDIS_HOST_PORT`

## Memcached
* `MEMCACHED_HOST`
* `MEMCACHED_HOST_PORT`
* `MEMCACHED_TIMEOUT`

## Zulip User Creation
* `ZULIP_USER_FULLNAME`
* `ZULIP_USER_DOMAIN`
* `ZULIP_USER_EMAIL`
* `ZULIP_USER_PASS`

## Zulip Settings
* `ZULIP_CUSTOM_SETTINGS`
* 

## Zulip Authentication Backends
* `ZULIP_AUTH_BACKENDS_*` (Possible items: `"EmailAuthBackend" "ZulipRemoteUserBackend" "GoogleMobileOauth2Backend" "ZulipLDAPAuthBackend"`)

## Zulip Secrets
* `ZULIP_SECRETS_*` (Possible items: `"email_password" "rabbitmq_password" "s3_key" "s3_secret_key" "android_gcm_api_key" "google_oauth2_client_secret" "dropbox_app_key" "mailchimp_api_key" "mandrill_api_key" "twitter_consumer_key" "twitter_consumer_secret" "twitter_access_token_key" "twitter_access_token_secret"`)

## Certificate generation
* `ZULIP_AUTO_GENERATE_CERTS`
* `ZULIP_CERTIFICATE_SUBJ`
* `ZULIP_CERTIFICATE_C`
* `ZULIP_CERTIFICATE_ST`
* `ZULIP_CERTIFICATE_L`
* `ZULIP_CERTIFICATE_O`
* `ZULIP_CERTIFICATE_CN`

## Camo
* `CAMO_KEY`
* `CAMO_URI`