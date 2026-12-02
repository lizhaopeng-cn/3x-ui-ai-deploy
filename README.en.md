# 3X-UI AI Deploy

[简体中文](./README.md) · **English**

Fill out one configuration block and give it to an AI assistant to deploy and verify your [3x-ui](https://github.com/MHSanaei/3x-ui) server. You choose the domain, services, and administrators. The assistant follows the runbook and reports what passed, what failed, and what remains untested.

This is an unofficial Markdown runbook, not a one-click installer. **[Open the deployment template (in Chinese)](./ai-server-proxy-deployment-template.md)**. The configuration keys are in English; you can ask your assistant to explain the settings and report its results in English.

## Quick start

1. **Get access ready.** You need an Ubuntu LTS or Debian server with SSH key access, sudo privileges, and a working recovery console. The default setup also needs a domain managed by Cloudflare, an administrator email address, a password manager, and an AI assistant with access to a terminal and the relevant cloud consoles.
2. **Fill in section 0 only.** Copy the template to a private directory **outside this repository**. Replace the YAML values marked `REQUIRED` (such as the server IP, SSH alias, and domain). Leave `AUTO` values for the assistant to resolve. Do not put passwords, private keys, or tokens in the YAML.
3. **Give the private copy to your assistant.** Use the prompt in §0.5. It starts with read-only checks of the server and domain before deploying the features you enabled. Complete third-party sign-ins, verification codes, and initial two-factor enrollment yourself.
4. **Test from your own device.** Import your standard subscription. Select each enabled node in turn, open a website, check the exit IP, and sign in to the panel once. If you enabled a Tailscale exit node, test it separately so its exit IP cannot mask a failed proxy test.

## What you get

| Component | How it works |
| --- | --- |
| VLESS/REALITY and Hysteria2 nodes | Enable either or both. The runbook verifies the TCP and UDP paths separately. |
| One subscription per person | By default, the same URL serves Clash/Mihomo YAML or a generic node list based on the client. Use your link on your own devices and give each friend a separate account. |
| A panel with no public management port | The default uses Cloudflare Tunnel and Access, with SSH local forwarding as a fallback. An SSH-only setup is also supported. |
| Encrypted backups and a recovery check | The runbook calls for a decryption and restore check, and distinguishes a successful server backup from a successful pull to your computer. |

Never commit a filled-in template, subscription URL or QR code, private panel path, deployment log, or backup to GitHub. Share the blank runbook, not your server configuration.
