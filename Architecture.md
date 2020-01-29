The high-level goal of libIPMeta is to provide a highly efficient mechanism for associating metadata with IP addresses. It was originally developed in the context of the UCSD Network Telescope project for doing IP geolocation and IP-ASN lookups for every packet captured.

To do this, there are two basic modules ("classes", "plugins") in the library: backends and providers.

A backend is a data structure that is capable of mapping from IP addresses (and prefixes) to some meta data. The library supports multiple backends because different applications have different performance requirements. For example, the patricia trie data structure is relatively memory efficient, but compared with the "big array" data structure, very slow to perform lookups. Abstracting backends behind a common interface like this allows new data structures to be added in a way that existing applications can use them without needing any code changes.

xx providers