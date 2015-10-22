To use Google Apps authentication you will need to do the following steps:

1. Follow these steps to get your Google oauth2 client secret and client id.
    * Visit https://console.developers.google.com, setup an Oauth2 client ID that allows redirects to e.g. https://zulip.example.com/accounts/login/google/done/.`
    * Then click into the APIs and Auth section (in the sidebar on the left side of the page), APIs, then under "Social APIs" click on "Google+ API" and click the button to enable the API.
2. Add `GoogleMobileOauth2Backend` as an authentication backend to the `ZULIP_AUTH_BACKENDS` env var , if it doesn't exist create it in the `docker-compose.yml`.
    - Example: `ZULIP_AUTH_BACKENDS="EmailAuthBackend,GoogleMobileOauth2Backend"`
3. Add `ZULIP_SECRETS_google_oauth2_client_secret="YOUR_GOOGLE_CLIENT_SECRET"` to your `docker-compose.yml`
4. Add `ZULIP_SETTINGS_GOOGLE_OAUTH2_CLIENT_ID="YOUR_GOOGLE_CLIENT_ID"` to your `docker-compose.yml`
5. Start your docker Zulip (**Hint**: `docker-compose up`)

If you have any trouble setting Google Apps Authentication up, feel free to create a ticket.
***
See https://github.com/zulip/zulip/blob/master/zproject/local_settings_template.py#L27-L46
```
# Google Oauth requires a bit of configuration; you will need to go to
# do the following:
#
# (1) Visit https://console.developers.google.com, setup an
# Oauth2 client ID that allows redirects to
# e.g. https://zulip.example.com/accounts/login/google/done/.
#
# (2) Then click into the APIs and Auth section (in the sidebar on the
# left side of the page), APIs, then under "Social APIs" click on
# "Google+ API" and click the button to enable the API.
#
# (3) put your client secret as "google_oauth2_client_secret" in
# zulip-secrets.conf, and your client ID right here:
# GOOGLE_OAUTH2_CLIENT_ID=<your client ID from Google>

# If you are using the ZulipRemoteUserBackend authentication backend,
# set this to your domain (e.g. if REMOTE_USER is "username" and the
# corresponding email address is "username@example.com", set
# SSO_APPEND_DOMAIN = "example.com")
SSO_APPEND_DOMAIN = None
```