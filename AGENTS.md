# Agent instructions

## This repository is public: no private infrastructure, ever

`napplet/napshot` is open source and publicly readable, including its full Git history, branch names,
pull requests, issues and comments. Never write details of any private deployment into it. That covers:

- Hostnames, IP addresses (LAN, VPN or public), internal domains and routes (for example `*.sslip.io`)
- Server, host, project, environment or application names and UUIDs of a deployment platform
- SSH users, key names, jump hosts, host paths, volume names or service names of a real deployment
- Deployment manifests, runbooks, environment values, operator keys or identities of a real instance
- Commands or tooling from private repositories (for example a deployment CLI), and their names

This applies to files, commit messages, branch names, PR and issue titles and bodies, review comments,
screenshots and logs. Logs and screenshots must be scrubbed before they are posted anywhere public.

Deployment of a real instance belongs only in the operator's private infrastructure repository. This
repository may document *how to run* Napshot (Dockerfile, `compose.yaml`, generic environment settings,
placeholder endpoints such as `wss://relay.example.com`), never *where* or *how a particular instance* runs.

Before every commit, push or PR text, search for private details, and add the names of your own hosts,
servers and private repositories to the pattern:

```sh
git grep -n -i -E 'sslip|192\.168\.|10\.[0-9]+\.[0-9]+\.[0-9]+|172\.(1[6-9]|2[0-9]|3[01])\.|\.lan\b|\.internal\b|tailscale|ssh '
```

If something private was already pushed, removing it in a new commit is not enough: rewrite the history,
force-push every branch, scrub PR and issue text, and tell the maintainer so cached copies can be purged.
