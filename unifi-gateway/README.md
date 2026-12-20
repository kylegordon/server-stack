# unifi-gateway

[`amd989/unifi-gateway`](https://github.com/amd989/unifi-gateway) on homeauto. It reads the
OPNsense HA pair's REST API and sends inform packets to the UniFi controller (the `unifi`
stack), so the firewall shows up there as a Gateway Lite. Nothing is installed on the
firewalls, and nothing UniFi does is pushed back to OPNsense.

Only the HA pair is covered. A UniFi site takes one gateway, so `opnsense-vpn` would need
its own site and a second instance.

Upstream has not tested Network 11, which the `unifi` stack runs.

## How it is wired

- `OPNSENSE_API_URL` is the LAN CARP VIP, so the API calls follow whichever node is master.
- The controller identifies the gateway by its LAN MAC. Left alone, the daemon reports the
  physical LAN MAC of whichever node answers, so the identity would follow the master.
  `UNIFI_GW_LAN_MAC` pins it: the entrypoint also puts that MAC on the LAN port
  (`UNIFI_GW_PORTS`), which is what fixes the MAC and serial in the inform body. The LAN IP
  is not pinned and is the current master's own address. The WAN port's MAC is not pinned
  either: it is the MAC of whichever node answered first after the container started.
- The certificate pin (`OPNSENSE_CERT_SHA256`) matches one certificate, so both nodes must
  serve the same GUI certificate. With different certificates the gateway reports its links
  down after a failover.
- The container refuses to start unless all five values are set, none is a placeholder
  (Komodo passes a missing Variable through as the literal `[[...]]`), the MAC is a
  lower-case MAC and the URL is `https://host[:port]`. A refusal shows as a container that
  keeps restarting, with the reason in its log; the Komodo deploy itself still succeeds.
- The adoption state (device key) is in the `unifi_gateway_data` NFS volume.
- The API key is not read-only: OPNsense privileges are per page, and the Gateways and Kea
  pages also allow changes. The daemon only sends GET requests.

## Setup

1. On `opnsense-ha-1`, set **System → Settings → Administration → SSL Certificate** to a
   certificate that `opnsense-ha-2` also serves.
2. On `opnsense-ha-1`, add a user `unifi-gateway` (**System → Access → Users**) with a long
   random password and these privileges: **Status: Interfaces**, **System: Gateways**,
   **Diagnostics: ARP Table**, **Lobby: Dashboard**, **Diagnostics: System Activity**,
   **Diagnostics: Network Insight** (for client traffic, below), and
   **Services: DHCP: Kea(v4)** or **Services: Dnsmasq DNS/DHCP: Settings**, whichever serves
   DHCP. Create an API key for it and keep the downloaded `apikey.txt`.
3. Check **System → High Availability → Settings** synchronises **Users and Groups**, then
   synchronise, so the key also works on `opnsense-ha-2`.
4. Create the NFS directory on blackbird: `/srv/nfs4/docker_nfs/unifi-gateway/data/`. The
   container runs as root and must be able to write there, or it logs
   `Not adopting, the device key could not be saved`.
5. In Komodo, create the Variables (the key and secret as secret Variables):
   - `UNIFI_GATEWAY__OPNSENSE_API_URL`: `https://<LAN CARP VIP>`
   - `UNIFI_GATEWAY__OPNSENSE_API_KEY`, `UNIFI_GATEWAY__OPNSENSE_API_SECRET`: the values
     from `apikey.txt`, without the `key=` and `secret=` prefixes
   - `UNIFI_GATEWAY__OPNSENSE_CERT_SHA256`: the fingerprint printed by the command in
     `unifi-gateway.env.example`
   - `UNIFI_GATEWAY__LAN_MAC`: `opnsense-ha-1`'s physical LAN MAC, lower case
6. Take a backup of the UniFi controller.
7. Deploy the `unifi-gateway` stack in Komodo and read the container log before going on.
   It must be running, not restarting, and say
   `Waiting for you to click Adopt in the controller` with no `OPNsense API:` errors and no
   `No answer from the router API yet`. With a wrong key, URL or fingerprint the gateway
   still offers itself for adoption and then reports every link down.
8. In the controller, adopt the pending Gateway Lite. The log then says
   `Device adopted, starting inform loop`.

## Client traffic

With a Gateway Lite adopted, the controller takes live client speeds from the gateway only,
so every client shows 0 bps without them, WiFi clients included (access points still add
usage). `OPNSENSE_CLIENT_TRAFFIC=true` (set in the compose file) makes the daemon read
per-client NetFlow totals from OPNsense and report them. It needs two things on the
firewalls:

1. On `opnsense-ha-1`, **Reporting → NetFlow**: set **Listening interfaces** to the WAN and
   every network whose clients should be counted, **WAN interfaces** to the WAN (without it
   downloads are counted for the router, not the client), and tick **Capture local**. This
   costs the firewall some CPU and disk.
2. Give the `unifi-gateway` user the **Diagnostics: Network Insight** privilege.

`opnsense-ha-2` needs both as well, or clients show no traffic while it is master: check
them there after a synchronise. Each node keeps its own NetFlow data.

Until both are in place every client is reported with zero traffic. The log says why, but
only once per container start, so search the whole log and not just its tail:
`the API user needs the "Diagnostics: Network Insight" privilege` (it keeps retrying every
5 minutes without logging again) or, after 30 minutes without data,
`OPNsense has recorded no NetFlow data`. Nothing is logged when NetFlow runs but is set up
wrongly: a network missing from **Listening interfaces** shows its clients at zero, and a
missing **WAN interfaces** shows uploads only.

Limits: speeds are averages that arrive minutes late, and a long transfer only shows when it
ends or after NetFlow's 30 minute active timeout. Counting starts again from zero when the
container starts. IPv4 only, and only traffic that passes through OPNsense, so two devices
on the same network talking to each other are not counted. Traffic of a client that has left
the ARP table by the time its totals arrive is dropped. Around a failover the totals of one
node are compared with the other's: traffic from that window is lost, and failing back
within the hour can count up to 50 minutes of the first node's traffic twice (only when the
second node also runs NetFlow). Upstream has not tried this on a controller with real access
points.

## Removing it

Stop the container before forgetting the gateway in the controller. If the controller
resets the device (`setdefault`), the daemon clears its adoption state and exits, the
restart policy starts it again, and it reappears as pending adoption. To adopt from
scratch, also empty the NFS directory.

Upstream documents an undeletable leftover WAN network after removing an emulated USG. It
does not say whether that also happens with the Gateway Lite model used here, which is why
step 6 takes a backup.

## Changing things later

- Replacing the GUI certificate: update `UNIFI_GATEWAY__OPNSENSE_CERT_SHA256` and press
  Deploy (a Variable change is not a config change). The log says
  `does not match the pinned SHA-256 fingerprint` when the pin is stale.
- Moving the controller: once adopted, the daemon informs to the URL saved in the volume and
  ignores `UNIFI_ADOPT_URL`, so a new controller address means adopting again.
- Never change `UNIFI_GATEWAY__LAN_MAC` after adoption: the controller would see a new
  device.
