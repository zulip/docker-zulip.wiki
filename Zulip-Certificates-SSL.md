You can add your certificate in the `certs` directory at the volumes mount point, for example by default `/opt/docker/zulip/zulip/`, the certificates folder would be at `/opt/docker/zulip/zulip/certs`.

If no certificates are present on run, certificates will be created automatically for you.
You can set some environment variables to change the automatically generated certificates, see [Certificates Env Vars](https://github.com/Galexrt/docker-zulip/wiki/Env-Vars#certificate-generation).