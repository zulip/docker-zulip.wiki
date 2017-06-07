# TL;DR
To upgrade, you stop all zulip containers. Repull all images and start up the containers again.

***

(Optional) Back up your Zulip database data directory first `/opt/docker/zulip/postgresql/data/` (path can be found in `docker-compose.yml`).

# Using `docker-compose`
You run: `docker-compose stop` and `docker-compose rm`

Run to pull the `v1.6.0` version of this image: `docker pull quay.io/galexrt/zulip:v1.6.0`

Edit your `docker-compose.yml` to point to the new image version, e.g.:
```yml
zulip:
    image: "quay.io/galexrt/zulip:1.6.0-0"
```

To start zulip again, run: `docker-compose up`

(Add `-d` after the up to let the zulip containers run in the background)

That's it. Zulip is now running the version you pulled.