## Production use Authentication Backends
* `zproject.backends.EmailAuthBackend`
    * It is used by default. It uses email and password. Login data is stored in the database.
* `zproject.backends.ZulipRemoteUserBackend`
    * **Don't use this! It hasn't been "implemented" into the container yet and from the current point wont be "implemented".** - _If you need this badly, create a ticket, in which you are trying to convince me "Why I, Galexrt should implement this into the container". Thanks!_
* `zproject.backends.GoogleMobileOauth2Backend`
    * See [Zulip-GoogleApps-Authentication](Zulip-GoogleApps-Authentication) for more details
* `zproject.backends.ZulipLDAPAuthBackend`
    * See [Zulip-LDAP-Authentication](Zulip-LDAP-Authentication) for more details