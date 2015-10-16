### Server-side usage
The following steps outline how you can use *spray-hawk* on a server app using *spray-routing*

#### 1. Import *spray-hawk* to your project

``` scala
import com.ryanbrozo.spray.hawk._
````

#### 2. Make your class extend the `HawkRouteDirectives` trait
The `HawkRouteDirectives` trait includes directives needed to handle authentication rejections and produce Hawk-related response headers

```scala
trait HawkServerService extends HttpService with HawkRouteDirectives
```

#### 3. Create a user model and make it extend the `HawkUser` trait
Extending the `HawkUser` trait allows your user model to define the key and the algorithm that will be used by *spray-hawk* to authenticate the requests.
``` scala
case class User(name: String, key: String, algorithm: HawkHashAlgorithms) extends HawkUser
```

#### 4. Provide a `UserRetriever` for your user model
A `UserRetriever` is a function defined as:
``` scala
UserRetriever[U <: HawkUser] = String => Future[Option[U]]
```
*spray-hawk* requires you to provide a `UserRetriever` for your user model so that it can retrieve a corresponding `HawkUser` with given `id` in the `Authorization` header or bewit credentials. 

Just like the `authenticate` directive, *spray-hawk* requires an implicit `ExecutionContext` since retrieving the user is wrapped in a `Future`

``` scala
val userCredentialsRetriever: UserRetriever[User] = { id =>
    Future.successful {
      if (id == "dh37fgj492je") Some(User("Bob", "werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn", HawkHashAlgorithms.HawkSHA256))
      else None
    }
  }
```
#### 5. Create a `HawkAuthenticator`
Once the above requirements are in place, create a `HawkAuthenticator` which will be passed to *spray-routing*'s `authenticate` directive:
``` scala
val hawkAuthenticator = HawkAuthenticator("myRealm", userCredentialsRetriever)

// In your route definition, pass hawkAuthenticator to the authenticate directive
authenticate(hawkAuthenticator) { user =>
  complete {
    s"Welcome to spray, ${user.name}!"
  }
}
```


#### 6. Add additional directives to your routes
To add the *Server-Authorization* header to your response, include the `withHawkServerAuthHeader` directive, passing your user credentials retriever.

If you used *Spray*'s `SimpleRoutingApp`, you should also include the `handleRejections` directive and pass the built-in `hawkRejectionHandler` so Hawk rejections will be handled properly. If you used `HttpService`, there is no need for this, since `hawkRejectionHandler` is implicitly defined and *Spray will pick it up automatically.
``` scala
withHawkServerAuthHeader(userCredentialsRetriever) {
  path("secured") {
    // Add handleRejections only if you used SimpleRoutingApp
    handleRejections(hawkRejectionHandler) {
      authenticate(hawkAuthenticator) { user =>
        complete {
          s"Welcome to spray, ${user.name}!"
        }
      }
    }
  }
}
```

#### Full Example:
``` scala
import akka.actor.{Actor, ActorSystem, Props}
import akka.io.IO
import com.ryanbrozo.spray.hawk._
import spray.can.Http
import spray.routing.HttpService

import scala.concurrent.{ExecutionContext, Future}

object Boot extends App {
  // we need an ActorSystem to host our application in
  implicit val system = ActorSystem("on-spray-can")

  // create and start our service actor
  val service = system.actorOf(Props[HawkServerActor], "hawk-server")

  // start a new HTTP server on port 8080 with our service actor as the handler
  IO(Http) ! Http.Bind(service, "localhost", port = 8080)
}

class HawkServerActor extends Actor with HawkServerService {

  def actorRefFactory = context

  def receive = runRoute(serverRoute)
}

/**
 * Spray server that demonstrates Hawk authentication. You can access it via http://localhost:8080/secured
 *
 */
trait HawkServerService extends HttpService with HawkRouteDirectives {

  implicit val executionContext: ExecutionContext = actorRefFactory.dispatcher

  /**
   * Our User model. This needs to extend the HawkUser trait for our UserCredentialsRetriever
   * to work
   */
  case class User(name: String, key: String, algorithm: HawkHashAlgorithms) extends HawkUser

  /**
   * Our user credentials retriever. Currently it returns 'Bob' along with his hawk credentials
   */
  val userCredentialsRetriever: UserRetriever[User] = { id =>
    Future.successful {
      if (id == "dh37fgj492je") Some(User("Bob", "werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn", HawkHashAlgorithms.HawkSHA256))
      else None
    }
  }

  val hawkAuthenticator = HawkAuthenticator("hawk-test", userCredentialsRetriever)

  val serverRoute =
    withHawkServerAuthHeader(userCredentialsRetriever) {
      path("secured") {
        authenticate(hawkAuthenticator) { user =>
          get {
            complete {
              s"Welcome to spray, ${user.name}!"
            }
          } ~
            post {
              entity(as[String]) { body =>
                complete {
                  s"Welcome to spray, ${user.name}! Your post body was: $body"
                }
              }
            }
        }
      }
    }
}
```