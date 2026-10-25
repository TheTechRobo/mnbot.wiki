The mnbot client (not the tracker) has a preconfigured Quadlet setup in addition to docker compose. This setup also has better isolation from other services on the system, as the containers do not have their own IP addresses.

> [!NOTE]
> It is strongly recommended to be familiar with the Docker Compose instructions first (unless you have external guidance i.e. me). Please see the Deploying page for more information.

> [!NOTE]
> If you already have volumes named systemd-rethinkdb or systemd-warcprox, they will conflict. Change the volume definitions to have unique names if you have to (possibly using a `.conf` dropin if you don't want it tracked by Git).

1. Go into `client/_quadlets`. For each `*.d` directory, copy the .conf.example file to .conf and change it as needed. There are some variables that absolutely need to be filled in, and you may also want to disable debugging ports if isolation from other services on the system is necessary.
2. Go back to the root of the repo. `ln -s "$(pwd)/client" ~/.config/containers/...`
3. `systemctl --user daemon-reload`
4. `systemctl --user start mnbot-client`
5. [make sure the client works and can successfully run jobs]
6. `systemctl --user start mnbot-warcupload`

The Quadlets run in their own pod (mnbot-client-pod).