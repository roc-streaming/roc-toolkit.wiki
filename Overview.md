Design
------

Roc's design is all about pipelines of connected *readers* or *writers*. This pattern is repeated on several levels:
* when processing network datagrams;
* when processing higher-level packets;
* when processing audio samples.

Pipeline begins with a *producer* or a *queue*, and ends with a *consumer* or a *queue*. Producer and consumer are connected through a sequence of readers or writers, depending on pipeline direction.

Flow
----

Data flow detailed:
* [Server flow](https://github.com/roc-project/roc/wiki/Server-flow)

Modules
-------

Roc has a modular structure. Source code is divided into several modules, and we try to keep inter-module dependencies minimal. Dependencies should be specifies explicitly in `src/build-deps.json`. If some module use another module, and the dependency is not specified there, build will fail (well, it should).

Every module:
* has its own namespace;
* has its own source code directory and include path;
* has its own unit tests;
* has its own SCons target and may be built separately;
* is compiled into separate static library.

Module         | Description
-------------- | -------------
`roc_config`   | Global compile-time configuration options.
`roc_core`     | Lightweight general-purpose utility classes and wrappers for platform-dependent features.
`roc_datagram` | Protocol-independent network layer datagram processing (e.g. UDP).
`roc_packet`   | Protocol-independent application layer packet processing (e.g. RTP).
`roc_fec`      | FEC codecs. Acts at packet layer.
`roc_audio`    | Audio stream processing.
`roc_rtp`      | Implementation of packets using RTP.
`roc_pipeline` | Client and server pipeline construction. Glues `roc_datagram`, `roc_packet`, `roc_fec`, and `roc_audio` together to convert audio stream to datagrams (client) or datagrams to audio stream (server).
`roc_sndio`    | Sound I/O. Allows to read or write audio stream from/to file or device.
`roc_netio`    | Network I/O. Allows to send or receive datagrams.

**TODO:** add component diagram

Threads
-------

*TODO*

Portability
-----------

*TODO*
