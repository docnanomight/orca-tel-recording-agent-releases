# orca-tel-recording-agent releases

Release files for `orca-tel-recording-agent`, which keeps Orca recordings in sync on telephony servers. This repository holds only release files and `install.sh`; it has no source code.

Install or upgrade on a server (every flag is required; get the token from Telephony > Actions > Set up agent in the Orca console):

```sh
curl -fsSL https://github.com/docnanomight/orca-tel-recording-agent-releases/releases/download/v1.0.0/install.sh \
  | sudo sh -s -- --version v1.0.0 --url https://orca.nanomightai.com --token <token> \
    --user asterisk --group asterisk --sounds-dir /var/lib/asterisk/sounds/orca \
    --state-dir /var/lib/orca-tel-recording-agent --config /etc/orca-tel-recording-agent/agent.env
```

Each release has `orca-tel-recording-agent_<version>_linux_amd64.tar.gz`, `SHA256SUMS` and `install.sh`. `install.sh` checks the archive against `SHA256SUMS` before installing.
