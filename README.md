# Joshua-HQ

## Overview

Cloud fleet-management service for Joshua devices: a Python API, an agent gateway, database migrations and a web frontend. Local services run through Docker Compose.

## How it fits

![How Joshua-HQ fits in](docs/diagrams/system.drawio.svg)

Its agent gateway defines the `AgentLink` gRPC service for device connections. No client of that service was found in the other Joshua repositories (only a test stand-in here), so it is unconnected in the diagram.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
