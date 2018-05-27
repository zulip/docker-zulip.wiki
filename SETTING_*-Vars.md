## Common used SETTING_*
* `EXTERNAL_HOST`
    * **Required Value**
    * Description: Not setting this var will result in an error from Zulip
* `EMAIL_*`
    * See the other variables [Zulip Email SMTP Configuration](https://github.com/Galexrt/docker-zulip/wiki/Zulip-Email-SMTP-Configuration).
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
* `USE_X_FORWARDED_HOST`
    * Default: True
    * Value: `True` or `False`
    * Description: Quote from the `settings.py` "Make redirects work properly behind a reverse
* `TWITTER_CONSUMER_KEY`
    * Description: Twitter consumer key
* `TWITTER_CONSUMER_SECRET`
    * Description: Twitter consumer secret
* `TWITTER_ACCESS_TOKEN_KEY`
    * Description: Twitter access token key
* `TWITTER_ACCESS_TOKEN_SECRET`
    * Description: Twitter access token secret
