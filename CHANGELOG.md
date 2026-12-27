# Changelog

Notable changes to this repository, newest first.

## Unreleased

- Add the proprietary license notice, contributing guide, security policy and this changelog.

## 2026-12-27

- Standardise README and add getting started guide and system diagram

## 2026-12-23

- Switch license from MIT to AGPL-3.0, with a production license option

## 2026-12-04

- test: use a pullable MinIO image
- test: provide Postgres and MinIO to the containerised tests
- build: no-sudo setup; .basecamp.yml runs make only
- ci: add Docker Compose where the build needs it [skip ci]
- ci: install docker-buildx for BuildKit builds [skip ci]
- ci: set up Basecamp pipeline for a clean runner [skip ci]

## 2026-12-03

- Add Basecamp pipeline [skip ci]

## 2026-12-02

- fix(docker): anchor build paths to the repo root
- build: make the Docker build the default make target

## 2026-12-01

- Initial public release of Joshua-HQ
