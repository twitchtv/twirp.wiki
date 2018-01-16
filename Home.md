[[https://git-aws.internal.justin.tv/common/twirp/blob/master/logo.png|alt=twirp_logo]]

Twirp allows you to easily create Go RPC services and clients.

![overview_diagram.png](https://git-aws.internal.justin.tv/common/twirp/blob/master/overview_diagram.png)

To make a Twirp service:

  1. Define your service in a **Proto** file.
  2. Use the `protoc` command to generate go code from the **Proto** file, it will generate an **interface**, a **client** and some **server utils** (to easily start an http listener).
  3. Implement the generated **interface** to implement the service.

For example, a HelloWorld **Proto** file:
```protobuf
syntax = "proto3";
package code.justin.tv.example.helloworld;
option go_package = "helloworld";

service HelloWorld {
  rpc Hello(HelloReq) returns (HelloResp);
}

message HelloReq {
  string subject = 1;
}

message HelloResp {
  string text = 1;
}
```

From which Twirp can auto-generate this **interface** (running the `proto` command):
```go
type HelloWorld interface {
    Hello(context.Context, *HelloReq) (*HelloResp, error)
}
```

You provide the **implementation**:
```go
package main

import pb "code.justin.tv/example/helloworld"

type HelloWorldServer struct {}

func (s *HelloWorldServer) Hello(ctx context.Context, req *pb.HelloReq) (hat *pb.HelloResp, error) {
    return &pb.HelloResp{Text: "Hello "+req.Subject}, nil
}

// Run the implementation in a local server
func main() {
    twirpHandler := pb.NewHelloWorldServer(&HelloWorldServer{}, nil, nil)
    // You can use any mux you like - NewHelloWorldServer gives you an http.Handler.
    mux := http.NewServeMux()
    // The generated code includes a const, <ServiceName>PathPrefix, which
    // can be used to mount your service on a mux.
    mux.Handle(pb.HelloWorldPathPrefix, twirpHandler)
    http.ListenAndServe(":8080", mux)
}
```

And voila! Now you can just use the auto-generated **Client** to make remote calls to your new service:
```go
client := pb.NewHelloWorldProtobufClient("http://localhost:8000", &http.Client{})

resp, err = client.Hello(context.Background(), &pb.HelloReq{Subject: "World"})
if err != nil {
    fmt.Println(resp.Text) // prints "Hello World"
}
```

There's no need to worry about JSON serialization or HTTP verbs/routes! Twirp [routing and serialization](https://git-aws.internal.justin.tv/common/twirp/wiki/HTTP-Routing-and-Serialization) handles that for you, reducing the risk of introducing bugs. Both JSON and Protobuf are supported. The [Protobuf protocol](https://developers.google.com/protocol-buffers/docs/proto3) is designed to allow backwards compatible changes (unlike JSON, it is trivial to rename fields), it is faster than JSON and also works well as documentation for your service, because it is easy to tell what a service does by just looking at the Proto file.

Guides:

 * [Install Twirp](https://git-aws.internal.justin.tv/common/twirp/wiki/Install-and-Update-Twirp): instructions to install or upgrade Twirp tools for code auto-generation (protoc, protoc-gen-go and protoc-gen-twirp).
 * [Usage Example](https://git-aws.internal.justin.tv/common/twirp/wiki/Usage-Example:-Haberdasher): step by step guide to build an awesome Haberdasher service.
 * [Twirp Errors](https://git-aws.internal.justin.tv/common/twirp/wiki/Errors): `twirp.Error` interface and error codes used by Twirp services.
 * [Protobuf and JSON](https://git-aws.internal.justin.tv/common/twirp/wiki/Protobuf-and-JSON): are both supported for message serialization.
