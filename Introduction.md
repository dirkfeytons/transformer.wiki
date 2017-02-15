A brief introduction to why Transformer was created and define some terminology that is used throughout the codebase.

# TR-069
## Description

[Broadband Forum](https://www.broadband-forum.org/) defined a protocol for network service providers to remotely manage deployed network devices (CPEs) from an Auto-Configuration Server (ACS). This protocol is described in Technical Report 069, or TR-069 for short. Several versions have been released; the latest one (Amendment 5 at the time of writing) can be [downloaded](https://www.broadband-forum.org/technical/download/TR-069.pdf) from the BBF website.

As described in the specification the protocol is intended to be used for the following 
* Auto-configuration and dynamic service provisioning
* Software/firmware image management
* Software module management
* Status and performance monitoring
* Diagnostics

## Protocol Overview

Communication between CPE and ACS primarily happens using RPCs encoded in SOAP over HTTP(S). Most of the time it's the CPE who decides to contact the ACS (because of a periodic timer expiring, an earlier configured timestamp is reached, a notification needs to be delivered, ...) but the ACS can trigger a CPE by means of a _Connection Request_ to setup a new connection.

When a connection with the ACS is established by the CPE it will initiate a new session by sending an _Inform_ RPC to the ACS, who will acknowledge it with an _InformResponse_ message. After that additional RPCs can be invoked.

Some often used RPCs are:


# Datamodels

# Transformer
