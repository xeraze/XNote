# Security Policy

## About this repository

Lightweight desktop notes app for Windows built with Avalonia (C#) - everything stays local, no accounts and no cloud.

## Supported Versions

Only the latest code on the default branch receives security fixes. Older versions, forks and archived copies are provided as-is.

## Reporting a Vulnerability

Please do not report vulnerabilities through public issues, pull requests or discussions.

Use GitHub's private vulnerability reporting: open the **Security** tab of this repository and click **Report a vulnerability**. Include:

- a description of the vulnerability and its potential impact;
- steps to reproduce or a proof of concept;
- affected files, endpoints or components, if known.

If the **Report a vulnerability** button is unavailable, contact the repository owner privately via their GitHub profile.

## Response

- Acknowledgement within 7 days.
- Status updates at least every 14 days until resolution.
- Fixes and disclosure timing are coordinated with the reporter.

## Scope

- Local exploitation: path traversal, arbitrary file write or code execution through files the app opens or writes.
- Unsafe parsing of imported media or documents that runs code or leads to an exploitable state.
- Leak of local user data beyond what the app documents.

## Out of Scope

- Issues that require prior physical or administrative access to the machine.
- Vulnerabilities in third-party codecs, models or the operating system.
- Minor UI glitches.
