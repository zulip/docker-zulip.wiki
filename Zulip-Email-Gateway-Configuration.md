**The variables have to be prefixed with `ZULIP_SETTINGS_`** in your `docker-compose.yml`.

## Email Gateway configuration variables
* `EMAIL_GATEWAY_PATTERN`
    * Description: `It should be one of the following:
   %s@zulip.example.com (for local delivery)
   username+%s@example.com (for polling if EMAIL_GATEWAY_LOGIN=username@example.com)`, Taken from Zulip's `local_settings_template.yml`
* `EMAIL_GATEWAY_BOT`
    * Default: `emailgateway@zulip.com`
    * Description: The email of the Zulip bot that the email gateway should post as
* `EMAIL_GATEWAY_LOGIN`
    * Default: `""`
    * Description: IMAP login
* `EMAIL_GATEWAY_PASSWORD`
    * Default: `""`
    * Description: IMAP password
* `EMAIL_GATEWAY_IMAP_SERVER`
    * Default: `""`
    * Description: IMAP server address
* `EMAIL_GATEWAY_IMAP_PORT`
    * Default: `993`
    * Description: IMAP server port
* `EMAIL_GATEWAY_IMAP_FOLDER`
    * Default: `"INBOX"`
    * Description: The IMAP folder name to check for emails, emails sent to `EMAIL_GATEWAY_PATTERN` must be delivered to this folder

***

See for more details https://github.com/zulip/zulip/blob/master/zproject/local_settings_template.py#L151-L202