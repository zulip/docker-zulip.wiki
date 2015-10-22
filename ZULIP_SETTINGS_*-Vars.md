## Common used ZULIP_SETTINGS_*
* `EXTERNAL_HOST`
    * **Required Value**
    * Description: Not setting this var will result in an error from Zulip
* `TIME_ZONE`
    * Description: Set the timezone of your Zulip instance, see  http://en.wikipedia.org/wiki/List_of_tz_zones_by_name
* `LANGUAGE_CODE`
    * Description: See http://www.i18nguy.com/unicode/language-identifiers.html
* `USE_X_FORWARDED_HOST`
    * Default: True
    * Value: `True` or `False`
    * Description: Quote from the `settings.py` "Make redirects work properly behind a reverse proxy"
* `EMAIL_HOST`
    * Description: SMTP server host
* `EMAIL_PORT`
    * Default: `25`
    * Description: SMTP server port
* `EMAIL_HOST_USER`
    * Description: SMTP username
* `EMAIL_HOST_PASSWORD`
    * Description: SMTP user password
* `EMAIL_USE_TLS`
    * Value: `True` or `False`
* `EMAIL_USE_SSL`
    * Value: `True` or `False`
    * Description: Enable SSL for SMTP server
* `DEFAULT_FROM_EMAIL`
    * Description: ZULIP_SETTINGS_EMAIL_HOST
* `NOREPLY_EMAIL_ADDRESS`
    * Description: Noreply email address
* `ADMIN_DOMAIN`
    * Description: Zulip admin domain
* `ZULIP_ADMINISTRATOR`
    * Description: User with this email will be an admin
* `S3_KEY`
    * Description: Amazon S3 Key
* `S3_SECRET_KEY`
    * Description: Amazon S3 Secret Key
* `S3_BUCKET`
    * Description: Amazon S3 Bucket for file uploads
* `S3_AVATAR_BUCKET`
    * Description: Amazon S3 Bucket for avatar uploads
* `NAME_CHANGES_DISABLED`
    * Default: `False`
    * Value: `True` or `False`
    * Description: Allow name changes for users
* `TWITTER_CONSUMER_KEY`
    * Description: Twitter consumer key
* `TWITTER_CONSUMER_SECRET`
    * Description: Twitter consumer secret
* `TWITTER_ACCESS_TOKEN_KEY`
    * Description: Twitter access token key
* `TWITTER_ACCESS_TOKEN_SECRET`
    * Description: Twitter access token secret
* `MANDRILL_API_KEY`
    * Description: Mandrill API Key