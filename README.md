# Immich Photo Backup Setup Guide

An AI-agent skill that plans a safe Immich photo backup on your own mini
PC, NAS, or server. Immich is the open source self-hosted alternative to a
cloud photo service. The install is the easy part. This skill covers the
parts people get wrong: hardware sizing, where the database may live,
automatic phone backup, machine learning and its RAM needs, a 3-2-1 backup
of the database and the photo files, remote access without exposing the
raw port, and an upgrade routine with a rollback.

## What it does

- Checks your hardware against the official Immich requirements
- Walks the official Docker Compose install step by step
- Sets up automatic phone backup for the whole family
- Plans database and photo backups using the 3-2-1 rule
- Chooses safe remote access: VPN or HTTPS reverse proxy
- Covers upgrades, rollback, and the common failure fixes

## Get the skill

Available on Agensi for $2.99:
https://agensi.io/skills/immich-photo-backup-setup-guide

## Notes

This is an independent guide. It is not affiliated with the Immich project
and does not replace the official documentation at docs.immich.app.
Self-hosted means the backup is your responsibility. Immich is where the
photos live, not a backup of them.
