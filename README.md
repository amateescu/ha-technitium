# Technitium DNS Server for Home Assistant

A Home Assistant app (formerly add-on) that runs [Technitium DNS Server](https://technitium.com/dns/). It uses the [official Docker image](https://hub.docker.com/r/technitium/dns-server) without changes, so this repository only has a few configuration files.

To install it, add `https://github.com/amateescu/ha-technitium` as a repository in Home Assistant's app store. The setup is described in the [documentation](technitium/DOCS.md).

## New Technitium versions

`version` in [`technitium/config.yaml`](technitium/config.yaml) is also the tag of the Docker image. After it's changed here, Home Assistant offers the update.
