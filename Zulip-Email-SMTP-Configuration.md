## ZULIP_SETTINGS_EMAIL_* configuration Vars
* `ZULIP_SETTINGS_EMAIL_HOST`
    * Default: `"smtp.example.com"`
    * Description: SMTP server address
* `ZULIP_SETTINGS_EMAIL_PORT`
    * Default: `25`
    * Description: SMTP server port
* `ZULIP_SETTINGS_EMAIL_USE_TLS`
    * Default: `False`
    * Desription: Enable TLS when connecting to the SMTP server
* `ZULIP_SETTINGS_EMAIL_USE_SSL`
    * Default: `False`
    * Desription: Enable SSL when connecting to the SMTP server
* `ZULIP_SETTINGS_EMAIL_HOST_USER`
    * Default: `"noreply@example.com"`
    * Description: SMTP server username
* `ZULIP_SECRETS_email_password`
    * Description: SMTP server user password
* `NOREPLY_EMAIL_ADDRESS`
    * Description: Noreply email address
* `DEFAULT_FROM_EMAIL`
    * Description: The default email address the sent emails are from

***

See for details https://docs.djangoproject.com/en/1.8/ref/settings/