District Designer is no-code platform for creating full-featured blockchain applications. The goal is to provide non-technical users with a tool for creating customised web interface for popular blockchain use cases, such as a marketplace, tokens management or Token Curated Registry. All application data is decentralised on Ethereum smart-contracts and IPFS.

Modular structure of District Designer allows 3rd party developers to continuously add new features. Architecture of District Designer doesn't restrict it only to blockchain applications, although Ethereum blockchain stays the primary focus of district0x.

Following diagram explains overview of District Designer software architecture:

![District Designer Container Diagram](https://github.com/district0x/district-designer/blob/master/diagrams/district_designer_02_container.png)


* Glossary

#### System Architecture
* District Designer Client Side
* Decentralised Event Store (OrbitDB)
* Centralised Indexed Database (Datomic Cloud)
* District Designer Server
* District Designer Syncer

#### Modules

* District Designer Core Module
* Tokens Module
* Users Module
* Marketplace Module
* Token Curated Registry Module

#### Environments

* Test Environment
* Production Environment

#### 3rd Party Development

* Developing Custom Module
* Developing Custom Theme