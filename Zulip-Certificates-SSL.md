### Folder
You can add your certificate in the `certs` directory at the volumes mount point, for example when using the default `docker-compose.yml` the path on your host system would be `/opt/docker/zulip/zulip/` and resulting out of this, the certificates folder is at `/opt/docker/zulip/zulip/certs`. If it doesn't exist you can just create it.

### File names:
* Certificate: `zulip.combined-chain.crt`
* Key: `zulip.key`

**The certificate and key have to be named like above.**

***

**If no certificates are present, certificates will be created automatically for you.**

You can set environment variables to modify values of the generated certificates.
See here [Certificates Env Vars](https://github.com/Galexrt/docker-zulip/wiki/Env-Vars#certificate-generation).