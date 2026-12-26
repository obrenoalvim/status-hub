# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed

- Datadog shows its status again. Its old address started refusing requests, so it was always unreachable.
- The dashboard says when it cannot reach the server instead of showing old data or "loading..." forever. With no service selected it no longer says it is loading.
- Preview image and canonical address point to the right domain, and each page has a main landmark.

### Security

- Next.js updated from 16.3.4 to 16.5.3, which closes published security flaws.
