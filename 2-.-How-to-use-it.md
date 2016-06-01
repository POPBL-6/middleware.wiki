The middleware is a simple API, so, the methods provided by the API are very easy to use.

## Initial concepts of the Middleware initialization

The middleware is design to be flexible, so, the initial configuration is provided to the constructor of the API with a configuration file.

This configuration file must have this format: `<CONNECTION TYPE> -a <ADDRESS> -p <PORT>`

## Connection

The API provides to types of connections:
* **A simple TCP connection**: This connection will be unencrypted.
* **A SSL connection**: This connection will be encrypted.

So, depending on your implementation, you have to choose which type of connection you need.

### TCP connection

To initialize a TCP connection, you have to write a configuration file with this format:

`PSPortTCP -a <ADDRESS> -p <PORT>`
