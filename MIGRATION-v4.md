# Migrating from Immich v3 to v4

See the upstream [release notes](https://github.com/immich-app/immich/releases/tag/v4.0.0) and [migration guide](https://immich.app/blog/v4-migration) for app and API changes. This page covers this repo only.

## What changed

- **Database:** PostgreSQL 14 → 19. You need to do a one-time upgrade (below). The new image refuses to start on a v14 database, so your data is safe if you forget.
- **Server `/cache`:** upstream recommends mounting it now. It's optional: uncomment the line in `immich-server.container.d/01-library-volume.conf.example` and set a path. Without it, the cache is lost every time the container is recreated.
- **Machine learning:** `MACHINE_LEARNING_MODEL_REVISION=v2` is now the default, so it was removed from the units.

## Upgrading PostgreSQL

The `-upgrade` image runs `pg_upgrade` on startup. Inside your database volume, it creates the new cluster in `19/` and keeps the old one in `14.bak/`. The data is copied, so you need free space for a second copy of the database.

Commands are for rootful bash. For rootless, run them as the `immich` user and use `systemctl --user`.

1. Back up the database and stop Immich:
   ```bash
   systemctl stop immich-pod.service
   ```
2. Update the units from this repo.
3. Add a temporary drop-in that switches to the upgrade image:
   ```bash
   cat > immich-database.container.d/50-pg-upgrade.conf <<'EOF'
   [Container]
   Image=ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade

   [Service]
   TimeoutStartSec=1h
   EOF
   systemctl daemon-reload
   systemctl start immich-pod.service
   ```
   Starting the pod starts all of its containers. That's fine: the server waits until the database is healthy.
4. Check that the upgrade finished:
   ```bash
   journalctl -u immich-database.service | grep major-upgrade
   ```
   You should see `Major upgrade 14 -> 19 complete`. Then wait for the server to finish its migrations and index rebuild, until `systemctl status immich-server.service` shows `active (running)`.
5. Remove the drop-in and restart:
   ```bash
   rm immich-database.container.d/50-pg-upgrade.conf
   systemctl daemon-reload
   systemctl restart immich-pod.service
   ```
6. Once Immich works, delete `14.bak/` from your database folder.

**Rollback:** stop the pod and delete `19/`. Move the contents of `14.bak/` back into the database folder, then use the v3.4.3 units.

## Known issues

- **`data directory ".../19.tmp" has invalid permissions`** ([#93](https://github.com/jbtrystram/immich-podman-systemd/issues/93)). This only happens if you added `User=` or `UserNS=keep-id` to the database container. Run `chmod 0700` on the `19` folder, or remove those options during the upgrade.
- **`duplicate key value violates unique constraint "plugin_name_uq"`** on the first server start is harmless. It's fixed upstream ([immich#34214](https://github.com/immich-app/immich/issues/34214)).
