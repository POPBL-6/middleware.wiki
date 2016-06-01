# Initial concepts

The middleware that we have developed is a Java socket implementation to comunicate different programs between them. To achieve that, there must be clients program using this API and a broker to exchange the messages.

You can find more information about the broker in his [repo](https://github.com/POPBL-6/broker).

## Design

This middleware and broker uses a publish suscriber design to manage the messages between clients. A client can be a publisher and a suscriber.