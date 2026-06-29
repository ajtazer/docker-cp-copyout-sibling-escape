# Security policy

This repository is a **proof of concept** published for educational and
defensive purposes. It demonstrates a `docker cp` copy-out behaviour where a
process inside a container can race the copy so that a container-controlled file
lands in a sibling host directory outside the requested destination.

## Scope and intent

- The code is meant to be run only against systems you **own or are explicitly
  authorised to test**.
- It is not a turnkey attack tool: it requires an operator to initiate
  `docker cp` against a hostile container, and the reachable target is a
  prefix-sharing sibling directory, not an arbitrary host path.

## Reporting

If you are a maintainer, vendor, or downstream user and want to coordinate on
the underlying behaviour — or you have improvements to the PoC — please open an
issue on this repository, or contact the author:

- **Anuj Rawat** ([@ajtazer](https://github.com/ajtazer))

Please do not use this material to target systems without authorisation.
