Welcome to the Sedimark platform wiki! It contains documentation to install and get started the Sedimark marketplace and toolbox.

# Installation

The [platform repository](https://github.com/Sedimark/platform) is the entry point for prospective Sedimark participants to deploy all the necessary components to join the Sedimark ecosystem. If offers two ways to do so:
- a *marketplace only installation*: it is enough to become a Sedimark member and start providing offerings or consuming assets from other participants. It is a lightweight way to take a peek at the Sedimark ecosystem.
- a *full installation*: it contains both the marketplace and all the added value tools from the Sedimark toolbox. Ideal for users willing to leverage the power of Sedimark's data processing and AI modelling tools to boost their offerings.

## Prerequisites

Sedimark simplifies the deployment of its components by using Docker compose. The [official Docker documentation](https://docs.docker.com/compose/install/) gathers all information to install the Docker suite on the main platforms (Windows, Linux, MacOS).

To enable interactions between its participants, Sedimark requires a few of the participants' services to be exposed publicly, namely:
- the offering manager self-listing endpoints: to expose the participant's offerings in the Sedimark catalogue.
- the connector's data space protocol API: to enable transactions between participants.
- the participant's profile server: to expose the participant's description.

Consequently, participants need a domain name and to set a reverse-proxy such as Traefik or Nginx to expose such services.

## Marketplace only

All files to configure and install the marketplace can be found in the `mvm` directory in the root of the [platform repository](https://github.com/Sedimark/platform). So to get started:
```bash
git clone https://github.com/Sedimark/platform.git
cd platform/mvm
```

The marketplace components can be configured using environment variables. The fastest way to get started is to copy the provided example env file:
```bash
cp .env.example .env
```
Most of the default values in the environment will suffice to get most users started, however we do recommend users to take the time to modify default credentials such as databases passwords.

Then, the marketplace can be simply deployed using:
```bash
docker compose --env-file .env up -d
```
After a bit of time (typically less than 2/3 min), the marketplace should be available at http://localhost:3001 

## Marketplace and toolbox

# Getting started

## Marketplace

## Toolbox
