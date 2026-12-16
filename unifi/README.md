# UniFi OS Server

This stack runs the UniFi OS Server image from
[`lemker/unifi-os-server`](https://github.com/lemker/unifi-os-server) on
`homeauto`. [Network 11 uses PostgreSQL instead of MongoDB](https://github.com/lemker/unifi-os-server/releases/tag/v2.0.0).
The stack needs no separate database service.

## Storage

All persistent directories are NFS4 volumes exported by `172.24.32.5`:

```text
/srv/nfs4/docker_nfs/unifi-os-server/
  persistent/
  var-log/
  data/
  srv/
  var-lib-unifi/
  var-lib-mongodb/
  etc-rabbitmq-ssl/
```

Create all seven directories and verify the NFS ownership/permissions before
deploying. The container must be able to change ownership on the export.
The `data` volume holds both `/data/unifi/data` and `/data/postgresql`.
The `var-lib-unifi` and `var-lib-mongodb` mounts match upstream's legacy
layout. Leave them empty. Do not copy the old controller's database into them.

## Migrating from UniFi Network Application

1. Take a full `.unf` backup from the existing UniFi Network Application.
2. Confirm that the backup can be downloaded and keep it outside the old
   controller's data directory.
3. Confirm the NFS mounts are writable from `homeauto`. Record the current
   inform URL with `info` on an adopted device.
4. When ready for downtime, stop the old `unifi` stack in Komodo before
   merging. The old and new services share ports, and Komodo can deploy on
   sync. Keep the old Komodo variables for rollback.
5. After merging, confirm `traefik` and `unifi` have deployed the new
   revision, deploying manually in that order if needed. Open
   <https://unifi.viewpoint.house> and restore the `.unf` in Network.
6. Verify the site, users, settings, and devices before removing the old
   controller data.
7. If devices do not reconnect, set the inform URL on each device:

   ```console
   set-inform http://unifi.viewpoint.house:8080/inform
   ```

Do not delete `/docker/unifi-network-application` or
`/docker/unifi-network-application-database` until the restore and device
adoption have been verified. If the restore fails, stop UniFi OS Server,
revert the Compose and Komodo changes and redeploy the old stack with its
original data and variables.

## Network endpoints

Traefik serves the web UI on `https://unifi.viewpoint.house`. The host ports
match UniFi OS Server's documented ingress requirements: `8080` for device
communication and inform, `3478/udp` for STUN, `10001/udp` for discovery, and
`11443` for direct HTTPS access. The remaining published ports support
Identity Hub, hotspot, mobile speed test, syslog, AQMPS, and support-file
services.

The container presents a self-signed certificate on port 443. Traefik uses the
`unifi-https@file` transport, whose `insecureSkipVerify` setting applies only to
the UniFi backend.
