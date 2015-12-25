Design
------

Roc's design is all about pipelines of connected *readers* or *writers*. This pattern is repeated on several levels:
* when processing network datagrams;
* when processing higher-level packets;
* when processing audio samples.

Pipeline begins with a *producer* or a *queue*, and ends with a *consumer* or a *queue*. Producer and consumer are connected through a sequence of readers or writers, depending on pipeline direction.

Flow
----

* [Server flow](https://github.com/roc-project/roc/wiki/Server-flow)

Modules
-------

*TODO*

Threads
-------

*TODO*

Portability
-----------

*TODO*

Tests
-----

*TODO*