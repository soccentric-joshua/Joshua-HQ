# Getting started with Joshua-HQ

## Prerequisites

- Docker, Python 3 and Node.js (`make doctor` checks them).

## Build

```bash
make install
make build     # Docker images
```

## Run

```bash
make run                      # db, migrations, api, gateway, web
make seed EMAIL=you@example.com
make stop
```

## Test

```bash
make test
make docker-test
```

## Troubleshooting

No known issues recorded.
