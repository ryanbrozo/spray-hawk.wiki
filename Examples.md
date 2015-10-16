#### Example code
The [/server/](https://github.com/ryanbrozo/spray-hawk/tree/master/server) directory of the spray repository contains an example project that demonstrates a server-side usage of *spray-hawk. The [/client/](https://github.com/ryanbrozo/spray-hawk/tree/master/client) directory of the spray repository contains an example project for spray-client.

#### Running the examples
To run the server, you need SBT 0.13.x. Open a terminal window and run the following:
```
$ sbt "project spray-hawk-server" run
```
A secured site will be run in `http://localhost:8080/secured`. `curl`-ing or opening the link in a web browser should show a `The resource requires authentication, which was not supplied with the request` message, indicating a 401

To run the client, open another terminal window and run the following:
```
$ sbt "project spray-hawk-client" run
```
The client will connect to same URL, and you should get a `Welcome to spray, Bob!` message