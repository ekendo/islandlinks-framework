# IslandLinks

IslandLinks is Your Nerds, LLC's open-source framework for interoperable computing systems, portable data, local-first applications, and connected services. It organizes components by their deployment role rather than their programming language.

## Archipelago reference profiles

[Browse the current Archipelago device profiles and versioned manifest](https://your-nerds-portfolio.stirringgrant32.chatgpt.site/islandlinks-profiles/index.html). The catalog links to upstream source and official downloads, distinguishes supported and planned platforms, and is a reference selection rather than a certified operating-system distribution.

| Role | Profile | Purpose |
| --- | --- | --- |
| Peer | Cay | Handheld, mobile and web clients |
| UltraPeer | Harbor | Local workstations and capable peer nodes |
| Vendor | TradeWind | Commercial services, transactions and reconciliation |
| Provider | Reef | Storage, mapping and application services |
| Integrator | Compass | Knowledge, recommendations and interoperable adapters |
| Core | Bedrock | Shared contracts, identity, trust, device compatibility and distribution metadata |

## Public components

| Project | Roles | Public availability |
| --- | --- | --- |
| [SellReady](https://github.com/ekendo/islandlinks-sellready) | Peer | Apache-2.0 source; signed Android [release](https://github.com/ekendo/islandlinks-sellready/releases/tag/v1.0.0) |
| [ForexExecution Validator](https://github.com/ekendo/islandlinks-forexexecution-validator) | Peer, Vendor | Apache-2.0 source; Android beta on [Uptodown](https://forexexecution-validator.en.uptodown.com/android) |
| [Marketing Agent](https://github.com/ekendo/islandlinks-marketingagent) | Peer, Vendor, Provider, Integrator | Apache-2.0 source; manual edition runs locally from source. Prebuilt containers are not yet released. |

## Architecture direction

The framework favors local operation, open data formats, authenticated service discovery, versioned interfaces and user-controlled devices. HomeIsland is the planned local device and service manager; RemoteIsland is the planned service-host pattern. These are not public releases yet. New components ship independently when their source, dependencies, licensing and security have been reviewed. This repository contains the public index and documentation, not legacy implementation source.

## Licensing

The original content of this repository is licensed under [Apache License 2.0](LICENSE). Linked projects retain their own licenses and notices. Linking to third-party software or device documentation does not grant redistribution rights or imply certification.

[Your Nerds portfolio](https://your-nerds-portfolio.stirringgrant32.chatgpt.site)
