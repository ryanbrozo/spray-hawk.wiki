The following steps outline how you can use *spray-hawk* on a server app using [*spray-client*](http://spray.io/documentation/1.2.2/spray-client/)

#### 1. Import *spray-hawk* to your project

``` scala
import com.ryanbrozo.spray.hawk._
````

#### 2. Make your class extend the `HawkRequestBuilding` trait
``` scala
object HawkClient extends App with HawkRequestBuilding
```

#### 3. Define your `HawkCredentials`
Create a `HawkCredentials` instance containing the user's id, key and the algorithm to be used to compute the MAC of the request.
``` scala
val hawkCreds = HawkCredentials(
  "dh37fgj492je", 
  "werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn", 
  HawkHashAlgorithms.HawkSHA256
)
```

#### 4. Add the users credentials to *Spray*'s pipeline
Use the `addHawkCredentials` directive to add the Hawk `Authorization` header to your request
``` scala
val pipeline =
  addHawkCredentials("hawk-client")(hawkCreds, withPayloadValidation = true) ~>
  sendReceive ~>
  unmarshal[String]
    
val response = getPipeline {
  Get("http://localhost:8080/secured")
}    
```

#### Full Example:
``` scala
import akka.actor.ActorSystem
import akka.io.IO
import akka.pattern.ask
import com.ryanbrozo.spray.hawk._
import spray.can.Http
import spray.client.pipelining._

import scala.concurrent.Await
import scala.concurrent.duration._
import scala.util.{Failure, Success}

object HawkClient extends App with HawkRequestBuilding {

  implicit val system = ActorSystem("hawk-client")

  /**
   * Execution context for futures
   */
  import system.dispatcher

  val hawkCreds = HawkCredentials("dh37fgj492je", "werxhqb98rpaxn39848xrunpaw3489ruxnpa98w4rxn", HawkHashAlgorithms.HawkSHA256)

  val pipeline =
    addHawkCredentials("hawk-client")(hawkCreds, withPayloadValidation = true) ~>
      sendReceive ~>
      unmarshal[String]

  val response = pipeline {
    Get("http://localhost:8080/secured")
  }

  response onComplete {
    case Success(result) =>
      println(result)
    case Failure(error) =>
      println(s"Cannot retrieve URL: $error")
  }

  def shutdown(): Unit = {
    Await.result(IO(Http).ask(Http.CloseAll)(1.second),1.second)
    system.shutdown()
  }

}
```