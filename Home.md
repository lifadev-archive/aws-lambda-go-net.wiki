<a id="top" name="top"></a>

Welcome to **`eawsy/aws-lambda-go-net`** - A seamless way to execute Go web applications on AWS Lambda and AWS API Gateway.

This wiki is the main source of documentation for developers working with or contributing to the project.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Summary

[AWS Lambda][aws-lambda-home] lets you run code without provisioning or managing servers. 
[AWS API Gateway][aws-gtw-home] is a fully managed service that makes it easy for developers to create, publish, 
maintain, monitor, and secure APIs at any scale. 

This projects provides an AWS Lambda [network interface for Go][go-net-listener]. You can leverage AWS Lambda and AWS 
API Gateway to handle web requests using *any* [Go][golang-home] application framework.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Guide

> Although not required, we recommand you review [eawsy/aws-lambda-go][eawsy-runtime] first.

- [Getting Started](Getting Started) - Create and test a simple Hello World Lambda Web Application in Go.

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Preview

> Below are some examples with popular Go frameworks. These examples are not exhaustive.
  **You are free to use anything you want!**

```sh
go get -u -d github.com/eawsy/aws-lambda-go-net/...
```

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
### Using [Go][go-http-pkg]

```go
package main

import (
  "net/http"

  "github.com/eawsy/aws-lambda-go-net/service/lambda/runtime/net"
)

func handle(w http.ResponseWriter, r *http.Request) {
  w.Write([]byte("Hello, World!"))
}

func init() {
  go http.Serve(net.Listener(), http.HandlerFunc(handle))
}

func main() {}
```

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
### Using [Gin][gin-github]

```sh
go get gopkg.in/gin-gonic/gin.v1
```
```go
package main

import (
  "net/http"

  "github.com/eawsy/aws-lambda-go-net/service/lambda/runtime/net"

  "github.com/gin-gonic/gin"
)

func handle(ctx *gin.Context) {
  ctx.String(http.StatusOK, "Hello, %s!", ctx.Param("name"))
}

func init() {
  r := gin.Default()
  r.GET("/hello/:name", handle)
  go http.Serve(net.Listener(), r)
}

func main() {}
```

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
### Using [Iris][iris-github]

```sh
go get -u github.com/kataras/iris/iris
```
```go
package main

import (
  "github.com/eawsy/aws-lambda-go-net/service/lambda/runtime/net"
  "github.com/kataras/iris"
)

func handle(ctx *iris.Context) {
  ctx.Write("Hello, %s!", ctx.Param("name"))
}

func init() {
  iris.Get("/hello/:name", handle)
  go iris.Serve(net.Listener())
}

func main() {}
```

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
### Using [Gorilla][gorilla-github]

```sh
go get -u github.com/gorilla/mux
```
```go
package main

import (
  "fmt"
  "net/http"

  "github.com/eawsy/aws-lambda-go-net/service/lambda/runtime/net"

  "github.com/gorilla/mux"
)

func handle(w http.ResponseWriter, r *http.Request) {
  w.Write([]byte(fmt.Sprintf("Hello, %s!", mux.Vars(r)["name"])))
}

func init() {
  r := mux.NewRouter()
  r.HandleFunc("/hello/{name}", handle)
  go http.Serve(net.Listener(), r)
}

func main() {}
```

[<img src="raw/master/_asset/arrow-up.png" align="right">](#top)
## Support

  - [Contact us](Contact) and community members through various channels.
  - [Hire us][eawsy-hire-us] to help you build modern applications on AWS.

[eawsy-runtime]: https://github.com/eawsy/aws-lambda-go
[golang-home]: https://golang.org/
[aws-lambda-home]: https://aws.amazon.com/lambda/
[aws-gtw-home]: https://aws.amazon.com/api-gateway/
[go-net-listener]: https://golang.org/pkg/net/#Listener
[go-http-pkg]: https://golang.org/pkg/net/http/
[gin-github]: https://github.com/gin-gonic/gin
[iris-github]: https://github.com/kataras/iris
[gorilla-github]: https://github.com/gorilla/mux
[eawsy-hire-us]: https://docs.google.com/forms/d/e/1FAIpQLSfPvn1Dgp95DXfvr3ClPHCNF5abi4D1grveT5btVyBHUk0nXw/viewform
