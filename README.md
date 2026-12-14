# service-sms-me

![license](https://img.shields.io/github/license/open-horizon-services/service-sms-me) ![architecture](https://img.shields.io/badge/architecture-arm-green) ![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-sms-me.svg)

This service sends an SMS message to a specified phone number stating the
IP address of a specified network interface. It uses the
[Sinch](https://www.sinch.com/) SMS API: on startup, `sms.py` looks up the
IPv4 address of `INTERFACE_NAME`, posts one SMS to `TARGET_SMS_NUMBER`, and
then sleeps forever. Restarting the container sends a new message (with the
then-current address, which may have changed if DHCP reassigned it). The
container exposes no network port and runs no server.

## Prerequisites

**Sinch account:** Visit [Sinch](https://www.sinch.com/) and create an
account, then obtain the `SERVICE_PLAN_ID`, `API_TOKEN`, and a sender number
(`SENDER_SMS_NUMBER` — any virtual or real number on your Sinch account)
that you will need below.

**Docker:** Needed to build and run the container locally (`Dockerfile`
builds on `ubuntu:18.04` and installs `python3`, `net-tools`, `netifaces`,
and `requests`; the entrypoint is `python3 /sms.py`).

**Management Hub and edge node (only for publishing/deploying with Open
Horizon):** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start)
or have access to an existing hub, and install the Open Horizon agent
(`hzn`) on the edge node. The `publish-*` and `agent-*` Makefile targets
require `hzn` and `HZN_ORG_ID`.

## Installation

Clone the repository and edit the variables at the top of the `Makefile`:

```text
SERVICE_PLAN_ID      your Sinch plan ID
API_TOKEN            your Sinch API token
SENDER_SMS_NUMBER    sender number (virtual or real, on your Sinch account)
INTERFACE_NAME       network interface whose IP address you want to know (default: eth0)
TARGET_SMS_NUMBER    destination number, e.g. +15555551212
```

The Makefile defaults are `DOCKERHUB_ID=ibmosquito`, `SERVICE_NAME=sms-me`,
`SERVICE_VERSION=1.0.0`, `PATTERN_NAME=pattern-sms-me`, and `ARCH=arm`
(the architecture shield above reflects this `ARCH` value). Change
`DOCKERHUB_ID` if you push to your own registry account.

Then build the image:

```shell
make build
```

## Usage

Run the container (detached, `--restart unless-stopped`). The `docker run`
command must include `--net=host` so the container can discern the LAN IP
address assigned to `INTERFACE_NAME`; the Makefile `run` and `dev` targets
already do this and pass all five variables above as environment variables:

```shell
make run
```

Check your phone for the SMS (`make test` only prints that reminder).
`make dev` instead starts an interactive shell in the container with the
repository mounted at `/outside`.

To publish to Open Horizon and deploy on a registered node:

```shell
make push             # push the image to Docker Hub
make publish-service  # hzn exchange service publish -f service.json --pull-image
make publish-pattern  # hzn exchange pattern publish -f pattern.json
make agent-run        # hzn register --pattern "$HZN_ORG_ID/pattern-sms-me"
make agent-stop       # hzn unregister -f
```

## Advanced details

### Makefile targets

Cross-checked against the `Makefile` in this repository:

| Target | What it does |
| ------ | ------------ |
| `default` | `build`, then `run` |
| `build` | `docker build` the image |
| `dev` | Stop any old container, rebuild, run interactively with `/outside` mounted |
| `run` | Run detached with `--net=host` and the five environment variables above |
| `test` | Prints "Check your phone for an SMS!" |
| `push` | `docker push` the image |
| `publish-service` | Publish `service.json` to the exchange (`--pull-image`) |
| `publish-pattern` | Publish `pattern.json` to the exchange |
| `stop` | Remove the container (`docker rm -f sms-me`) |
| `clean` | Remove the image |
| `agent-run` | Register the node with `pattern-sms-me` |
| `agent-stop` | Unregister the node (`hzn unregister -f`) |

### Service definition

`service.json` declares no `requiredServices`, is `sharable: singleton`,
and lists only `INTERFACE_NAME` (default `eth0`) under `userInput`. Note
the gap: the Sinch credentials above are passed as environment variables
by the Makefile's local `run`/`dev` targets, but they are not declared in
`service.json`, so a deployed service gets only what its user input
provides. The `build` target also references an undefined `$(NAME)`
variable while `run`/`push`/`publish-*` use `$(SERVICE_NAME)` (`sms-me`);
pass `NAME=sms-me` to `make build` (e.g. `make build NAME=sms-me`) until
that is fixed.

### Notes

This container sends the LAN IP address message once on startup, then it
will sleep forever. If it is restarted (e.g., after a power cycle) it will
send a new message (possibly with a new IP address since the local DHCP
server may assign it a new one). This code is dumber than you might want
it to be since it does not monitor the IP address to see if it has changed
over time. But a reboot should fix it if its IP address changes. If anyone
wanted to submit a PR that does that monitoring and automates sending a
new message, that would be cool. :-)

## Authors

See [MAINTAINERS.md](MAINTAINERS.md):

| Name      | GitHub      | email                 |
| --------- | ----------- | --------------------- |
| Troy Fine | t-fine      | <troy.fine@ibm.com>      |
| John Walicki | johnwalicki | <walicki@us.ibm.com> |
