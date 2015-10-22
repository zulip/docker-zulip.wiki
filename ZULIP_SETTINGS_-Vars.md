## Common example ZULIP_SETTINGS_*
* `EXTERNAL_HOST`
    * **Required**
    * Description: Not setting this var will result in an error from Zulip
* `EMAIL_HOST`
    * Default: `smtp.example.com`
    * Description: Email smtp server host
* `EMAIL_PORT`
    * Default: `25`
    * Description: Email smtp server port
* `EMAIL_HOST_USER`
    * Description: Database server address
* `EMAIL_USE_TLS`
    * Value: `True` or `False`
    * Description: Database server address
* `DEFAULT_FROM_EMAIL`
    * Description: ZULIP_SETTINGS_EMAIL_HOST
* `NOREPLY_EMAIL_ADDRESS`
    * Description: Noreply email address
* `ADMIN_DOMAIN`
    * Description: Zulip admin domain
* `ZULIP_ADMINISTRATOR`
    * Description: Zulip administrator email