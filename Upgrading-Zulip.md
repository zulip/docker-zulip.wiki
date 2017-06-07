# TL;DR
To upgrade, you stop all zulip containers. Repull all images and start up the containers again.

***

# Using `docker-compose`

0. (Optional) Upgrading does not delete your data, but you may want to [back up your Zulip data](http://zulip.readthedocs.io/en/latest/prod-maintain-secure-upgrade.html#backups) just in case. You can find your docker data volumes in `docker-compose.yml`  e.g. `/opt/docker/zulip/postgresql/data/`.

1. Run: `docker-compose stop` and `docker-compose rm` to stop and remove the old containers (does not delete container data)

2. Pull the new image version, e.g. for `v1.6.0` run: `docker pull quay.io/galexrt/zulip:v1.6.0`

3. Edit your `docker-compose.yml` to point to the new image version, e.g.:
```yml
zulip:
    image: "quay.io/galexrt/zulip:1.6.0-0"
```

4. To start zulip again, run: `docker-compose up`
    (Add `-d` after the up to let the zulip containers run in the background)

That's it! Zulip is now running the version you pulled.
You can confirm you're running the latest version by running:
```bash
docker exec -it YOUR_ZULIP_CONTAINER_ID_HERE su -- zulip -c "cat /home/zulip/deployments/current/version.py"
```
(Replace `YOUR_ZULIP_CONTAINER_ID_HERE` with your container id, which you can find using `docker ps`)
