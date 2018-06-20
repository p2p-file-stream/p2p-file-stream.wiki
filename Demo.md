# p2p-file.stream
This repo contains a multi-module Maven project. This diagram shows the dependencies:
```
+---------------+      +------------+     +------------+
|               |      |            |     |            |
| accountserver |      | rendezvous |     |   client   |
|               |      |            |     |            |
+------+--------+      +-----+------+     +------+-----+
       |                     |                   |
       |                     |                   |
       |                     V                   |
       |              +------------+             |
       |              |            |             |
       +------------> |   shared   | <-----------+
                      |            |
                      +------------+
```

The module `accountserver` contains a Spring Boot application that stores accounts and nicknames. It exposes a rest-api that is used by the clients. All requests must be authenticated using a `Authorization: Bearer (...)` header containing a valid Auth0-JWT. When a nickname is requested, a signed nickname-JWT is returned that contains claims about this nickname and account. It uses Hibernate to communicate with a database (H2, SQLite, Postgres).

`rendezvous` is another Spring Boot application that has two tasks. It exposes a WebSocket endpoint for it's SessionService, that manages chat-requests and supplies clients with a chat-id. Users are authenticated using a nickname-JWT in the header. This acts as stateless authentication, because all information to construct a `Device` object is present in the token.

[SessionManagerTest](https://github.com/p2p-file-stream/p2p-file-stream/blob/master/rendezvous-server/src/test/kotlin/com/github/p2pfilestream/rendezvous/SessionManagerTest.kt)

This server also contains a WebSocket relay service. It matches two clients that provided the same chat-id during the WebSocket handshake, and relays all the messages between them.

Those servers are hosted on Heroku, and account-server makes use of a Postgresql database.

`shared` contains the domain-model and interfaces for communication. It also provides logic to encode and decode method calls on those interfaces to bytes, so that they can be send over WebSockets.

[encoding package](https://github.com/p2p-file-stream/p2p-file-stream/tree/master/shared/src/main/kotlin/com/github/p2pfilestream/encoding)

The Desktop client is a TornadoFX application (uses JavaFX). It contains the Graphical User Interface, the file streaming code, and it performs authentication using Auth0 in a `WebView`.

* Multi-threading [files package](https://github.com/p2p-file-stream/p2p-file-stream/tree/master/desktop-client/src/main/kotlin/com/github/p2pfilestream/client/files)
* [Testing](https://github.com/p2p-file-stream/p2p-file-stream/tree/master/desktop-client/src/test/kotlin/com/github/p2pfilestream/client/files)

## Continuous integration
* Github Pages https://www.p2p-file.stream/
* [Travis CI](https://travis-ci.org/p2p-file-stream/p2p-file-stream)
  * Upload jar to release-tag
* [Jenkins](https://jenkins.coldab.ga/blue/organizations/jenkins/p2p-file-stream/activity)
* Heroku
* Webhooks

## SonarQube

## Documentation
https://paper.dropbox.com/doc/Testplan-p2p-file-stream-oc7ZfN29XhiIBBuqxqIwE
https://paper.dropbox.com/doc/Analyse-Document-p2p-file-stream-db9uz00InXYi9BKoRjeju
https://paper.dropbox.com/doc/Software-Architecture-Document-p2p-file-stream-rCunPCgzlfVEEgWQCvd2T