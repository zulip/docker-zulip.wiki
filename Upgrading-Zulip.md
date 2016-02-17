# TL;DR
To upgrade, you stop all zulip containers. Repull all images and start up the containers again.

***

# Using `docker-compose`
You run: `docker-compose stop` and `docker-compose rm`

Run to pull the `v1.3.9` version of this image: `docker pull quay.io/galexrt/zulip:v1.3.9`

To start zulip again, run: `docker-compose up`

(Add `-d` after the up to let the zulip containers run in the background)

That's it. Zulip is now running the version you pulled.