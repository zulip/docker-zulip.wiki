## Common example ZULIP_SETTINGS_*
* `EXTERNAL_HOST`
    * **Required Value**
    * Description: Not setting this var will result in an error from Zulip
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
    * Description: Zulip administrator email