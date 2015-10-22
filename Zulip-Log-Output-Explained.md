**This page is made for everyone that thinks he has a bug or an error.**
I'll explain the parts of the logs, so you know why it isn't a bug or an error.

## zulip_1 log output

The secrets file gets created
```
zulip_1     | Generating and setting secrets ...
zulip_1     | Generated Camo config file /etc/default/camo
zulip_1     | Generated /etc/zulip/zulip-secrets.conf with auto-generated secrets!
zulip_1     | Secret found for "email_password". Added.
zulip_1     | Secrets generated and set.
```
If `/data/settings.py` not exists, `/data/settings.py` will be moved to the volume.
The `/data/settings.py` is linked to `/etc/zulip/settings.py`
```
zulip_1     | Creating settings.py link ...
zulip_1     | Setting Zulip settings ...
```
The certificates are getting automatically generated, because `ZULIP_AUTO_GENERATE_CERTS` is set to `True` and no certificates exist in the `/data/certs` directory.
```
zulip_1     | Certificates generation is true. Generating certificates ...
zulip_1     | Generating RSA private key, 4096 bit long modulus
zulip_1     | ...........................................................................................................................................................++
zulip_1     | ...................++
zulip_1     | e is 65537 (0x10001)
zulip_1     | writing RSA key
zulip_1     | Signature ok
zulip_1     | subject=/C=US/ST=Denial/L=Springfield/O=Dis/CN=zulip.zerbytes.net
zulip_1     | Getting Private key
zulip_1     | Certificates generation done.
zulip_1     | Adding authentication backend "EmailAuthBackend".
zulip_1     | Setting key "EMAIL_HOST_USER" to value "'noreply@zerbytes.net'".
zulip_1     | Setting key "NOREPLY_EMAIL_ADDRESS" to value "'noreply@zerbytes.net'".
zulip_1     | Setting key "EMAIL_HOST" to value "'smtp.1und1.de'".
zulip_1     | Setting key "EXTERNAL_HOST" to value "'zulip.zerbytes.net'".
zulip_1     | Setting key "ADMIN_DOMAIN" to value "'zerbytes.net'".
zulip_1     | Setting key "DEFAULT_FROM_EMAIL" to value "'ZerBytes Zulip <noreply@zerbytes.net>'".
zulip_1     | Setting key "ZULIP_ADMINISTRATOR" to value "'webmaster@zerbytes.net'".
zulip_1     | Zulip settings setup done.
zulip_1     | Configuring RabbitMQ ...
zulip_1     | RabbitMQ deleting user guest
zulip_1     | Deleting user "guest" ...
zulip_1     | RabbitMQ adding user zulip
zulip_1     | Creating user "zulip" ...
zulip_1     | RabbitMQ setting user tags "zulip"
zulip_1     | Setting tags for user "zulip" to [administrator] ...
zulip_1     | RabbitMQ setting permissions for user "zulip"
zulip_1     | Setting permissions for user "zulip" in vhost "/" ...
zulip_1     | RabbitMQ set permissions for user
zulip_1     | RabbitMQ configured.
zulip_1     | Checking zulip config ...
zulip_1     | Zulip config checked.
zulip_1     | Waiting for database server to allow connectionsInitiating  Database ...
zulip_1     | Recreating database structure ...
zulip_1     | ERROR:  permission denied to create role
zulip_1     | ALTER ROLE
zulip_1     | ERROR:  database "zulip" already exists
zulip_1     | CREATE SCHEMA
zulip_1     | Migrating database ...
zulip_1     | Operations to perform:
zulip_1     |   Synchronize unmigrated apps: staticfiles, pipeline
zulip_1     |   Apply all migrations: confirmation, sessions, guardian, zerver, sites, auth, contenttypes
zulip_1     | Synchronizing apps without migrations:
zulip_1     |   Creating tables...
zulip_1     |     Running deferred SQL...
zulip_1     |   Installing custom SQL...
zulip_1     | Running migrations:
zulip_1     |   Rendering model states... DONE
zulip_1     |   Applying contenttypes.0001_initial... OK
zulip_1     |   Applying contenttypes.0002_remove_content_type_name... OK
zulip_1     |   Applying auth.0001_initial... OK
zulip_1     |   Applying auth.0002_alter_permission_name_max_length... OK
zulip_1     |   Applying auth.0003_alter_user_email_max_length... OK
zulip_1     |   Applying auth.0004_alter_user_username_opts... OK
zulip_1     |   Applying auth.0005_alter_user_last_login_null... OK
zulip_1     |   Applying auth.0006_require_contenttypes_0002... OK
zulip_1     |   Applying confirmation.0001_initial... OK
zulip_1     |   Applying zerver.0001_initial... OK
zulip_1     |   Applying guardian.0001_initial... OK
zulip_1     |   Applying sessions.0001_initial... OK
zulip_1     |   Applying sites.0001_initial... OK
zulip_1     |   Applying zerver.0002_django_1_8... OK
zulip_1     |   Applying zerver.0003_custom_indexes... OK
zulip_1     |   Applying zerver.0004_userprofile_left_side_userlist... OK
zulip_1     |   Applying zerver.0005_auto_20150920_1340... OK
zulip_1     | Creating cache and third_party_api_results table ...
zulip_1     | Initializing Voyager database ...
zulip_1     | 2015-10-22 12:26:15,656 INFO     SimpleQueueClient connected (connecting took 0.095s)
zulip_1     | Successfully populated database with initial data.
zulip_1     | Database initiated.
zulip_1     | Starting zulip migration ...
zulip_1     | Operations to perform:
zulip_1     |   Synchronize unmigrated apps: staticfiles, pipeline
zulip_1     |   Apply all migrations: confirmation, sessions, guardian, zerver, sites, auth, contenttypes
zulip_1     | Synchronizing apps without migrations:
zulip_1     |   Creating tables...
zulip_1     |     Running deferred SQL...
zulip_1     |   Installing custom SQL...
zulip_1     | Running migrations:
zulip_1     |   No migrations to apply.
zulip_1     |   Your models have changes that are not yet reflected in a migration, and so won't be applied.
zulip_1     |   Run 'manage.py makemigrations' to make new migrations, and then re-run 'manage.py migrate' to apply them.
zulip_1     | Zulip migration done.
```
At this point supervisor starts and starts all required Zulip services.
```
zulip_1     | Starting zulip using supervisor ...
zulip_1     | ===
```
This is not an error, supervisor is always "warning" about running it as root without a direct configuration file specified.
```
zulip_1     | /usr/lib/python2.7/dist-packages/supervisor/options.py:295: UserWarning: Supervisord is running as root and it is searching for its configuration file in default locations (including its 
zulip_1     |   'Supervisord is running as root and it is searching '
zulip_1     | 2015-10-22 16:26:16,491 CRIT Supervisor running as root (no user in config file)
zulip_1     | 2015-10-22 16:26:16,492 WARN Included extra file "/etc/supervisor/conf.d/nginx.conf" during parsing
zulip_1     | 2015-10-22 16:26:16,492 WARN Included extra file "/etc/supervisor/conf.d/zulip.conf" during parsing
zulip_1     | 2015-10-22 16:26:16,492 WARN Included extra file "/etc/supervisor/conf.d/zulip_db.conf" during parsing
zulip_1     | 2015-10-22 16:26:16,492 WARN Included extra file "/etc/supervisor/conf.d/zulip_postsetup.conf" during parsing
zulip_1     | 2015-10-22 16:26:16,492 WARN Included extra file "/etc/supervisor/conf.d/cron.conf" during parsing
zulip_1     | 2015-10-22 16:26:16,493 INFO Creating socket unix:///home/zulip/deployments/fastcgi-socket
zulip_1     | 2015-10-22 16:26:16,493 INFO Closing socket unix:///home/zulip/deployments/fastcgi-socket
zulip_1     | 2015-10-22 16:26:16,509 INFO RPC interface 'supervisor' initialized
zulip_1     | 2015-10-22 16:26:16,509 CRIT Server 'unix_http_server' running without any HTTP authentication checking
zulip_1     | 2015-10-22 16:26:16,509 INFO supervisord started with pid 1
zulip_1     | 2015-10-22 16:26:17,510 INFO Creating socket unix:///home/zulip/deployments/fastcgi-socket
zulip_1     | 2015-10-22 16:26:17,511 INFO spawned: 'zulip-django' with pid 300
zulip_1     | 2015-10-22 16:26:17,512 INFO spawned: 'zulip-tornado' with pid 301
zulip_1     | 2015-10-22 16:26:17,513 INFO spawned: 'process-fts-updates' with pid 302
zulip_1     | 2015-10-22 16:26:17,513 INFO spawned: 'zulip-events-message_sender-4' with pid 303
zulip_1     | 2015-10-22 16:26:17,515 INFO spawned: 'zulip-events-message_sender-0' with pid 304
zulip_1     | 2015-10-22 16:26:17,516 INFO spawned: 'zulip-events-message_sender-1' with pid 305
zulip_1     | 2015-10-22 16:26:17,517 INFO spawned: 'zulip-events-message_sender-2' with pid 306
zulip_1     | 2015-10-22 16:26:17,518 INFO spawned: 'zulip-events-message_sender-3' with pid 307
zulip_1     | 2015-10-22 16:26:17,519 INFO spawned: 'cron' with pid 308
zulip_1     | 2015-10-22 16:26:17,520 INFO spawned: 'nginx' with pid 309
zulip_1     | 2015-10-22 16:26:17,521 INFO spawned: 'zulip-postsetup-create_user' with pid 310
zulip_1     | 2015-10-22 16:26:17,523 INFO spawned: 'zulip-events-error_reports' with pid 311
zulip_1     | 2015-10-22 16:26:17,524 INFO spawned: 'zulip-events-user-presence' with pid 312
zulip_1     | 2015-10-22 16:26:17,525 INFO spawned: 'zulip-deliver-enqueued-emails' with pid 313
zulip_1     | 2015-10-22 16:26:17,526 INFO spawned: 'zulip-events-slowqueries' with pid 314
zulip_1     | 2015-10-22 16:26:17,527 INFO spawned: 'zulip-events-email_mirror' with pid 315
zulip_1     | 2015-10-22 16:26:17,529 INFO spawned: 'zulip-events-user-activity-interval' with pid 316
zulip_1     | 2015-10-22 16:26:17,532 INFO spawned: 'zulip-events-confirmation-emails' with pid 317
zulip_1     | 2015-10-22 16:26:17,543 INFO spawned: 'zulip-events-missedmessage_mobile_notifications' with pid 318
zulip_1     | 2015-10-22 16:26:17,544 INFO spawned: 'zulip-events-signups' with pid 319
zulip_1     | 2015-10-22 16:26:17,545 INFO spawned: 'zulip-events-digest_emails' with pid 320
zulip_1     | 2015-10-22 16:26:17,555 INFO spawned: 'zulip-events-missedmessage_reminders' with pid 321
zulip_1     | 2015-10-22 16:26:17,556 INFO spawned: 'zulip-events-user-activity' with pid 322
zulip_1     | 2015-10-22 16:26:17,557 INFO spawned: 'zulip-events-feedback_messages' with pid 323
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-django entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-tornado entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: process-fts-updates entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-message_sender-4 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-message_sender-0 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-message_sender-1 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-message_sender-2 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-message_sender-3 entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: cron entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: nginx entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-postsetup-create_user entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-error_reports entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-user-presence entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-deliver-enqueued-emails entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-slowqueries entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-email_mirror entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-user-activity-interval entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-confirmation-emails entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,171 INFO success: zulip-events-missedmessage_mobile_notifications entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,172 INFO success: zulip-events-signups entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,172 INFO success: zulip-events-digest_emails entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,172 INFO success: zulip-events-missedmessage_reminders entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,172 INFO success: zulip-events-user-activity entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
zulip_1     | 2015-10-22 16:26:19,172 INFO success: zulip-events-feedback_messages entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
```
The exit status 200 means in this case, that everything is okay.
I could have let this script end on exit status 0, but I changed it because HTTP says 200 = good ;)
```
zulip_1     | 2015-10-22 16:26:26,850 INFO exited: zulip-postsetup-create_user (exit status 200; expected)
```