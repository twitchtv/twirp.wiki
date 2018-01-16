Sometimes, you need to send custom HTTP headers.

For Twirp, HTTP headers are a transport implementation detail. You should not have to worry about them, but maybe your HTTP middleware requires them.

## Client side

### Send HTTP Headers with client requests

Use `twirp.WithHTTPRequestHeaders` to attach the `http.Header` to a particular `context.Context`, then use that context in the client request:
```go
// Given a client ...
client := haberdasher.NewHaberdasherProtobufClient(addr, &http.Client{})

// Given some headers ...
header := make(http.Header)
header.Set("Twitch-Authorization", "uDRlDxQYbFVXarBvmTncBoWKcZKqrZTY")
header.Set("Twitch-Client-ID", "FrankerZ")

// Attach the headers to a context
ctx := context.Background()
ctx, err := twirp.WithHTTPRequestHeaders(ctx, header)
if err != nil {
  log.Printf("twirp error setting headers: %s", err)
  return
}

// And use the context in the request. Headers will be included in the request!
resp, err := client.MakeHat(ctx, &haberdasher.Size{Inches: 7})
```

### Read HTTP Headers from responses

Twirp client responses are structs that depend only on the Protobuf response. HTTP headers can not be used by the Twirp client in any way.

However, remember that the Twirp client is instantiated with an `http.Client`, which can be configured with any `http.RoundTripper` transport. You could make a RoundTripper that reads some response headers and does something with them.

## Server side

### Send HTTP Headers on server responses

In your server implementation code, set response headers one by one with the helper `twirp.SetHTTPResponseHeader`, using the same context provided by the handler. For example:

```go
func (h *myServer) MyRPC(ctx context.Context, req *pb.Req) (*pb.Resp, error) {

  // Add Cache-Control custom header to HTTP response
  err := twirp.SetHTTPResponseHeader(ctx, "Cache-Control", "public, max-age=60")
  if err != nil {
    return nil, twirp.InternalErrorWith(err)
  }

  return &pb.Resp{}, nil
}
```

### Read HTTP Headers from requests

Twirp server methods are abstracted away from HTTP, therefore they don't have direct access to HTTP Headers.

However, they receive a `context.Context` as parameter, that can be modified by HTTP middleware before being used by the twirp method.

Lets say you want to read the 'X-My-Header' HTTP header inside a twirp server method, you could do the following:

 * Make sure that the Twirp server `http.Handler` is wrapped with middleware. For example, using a goji mux with middleware.
 * On the middleware wrapper, read the 'X-My-Header' HTTP header from the request, and add it to the context. For example: `ctx = context.WithValue(ctx, xMyHeaderKey, req.Header().Get("X-My-Header"))`.
 * Make a helper function that can read that value from the context, and expose that in your service implementation. For example: `func xMyHeader(ctx context.Context) string { return ctx.Value(xMyHeaderKey).(string) }`

Now you can easily read the header, without having to directly access the HTTP layer:
```go
func (h *myServer) MyRPC(ctx context.Context, req *pb.Req) (*pb.Resp, error) {
  h := xMyHeader(ctx) // Read custom header
  // ...
  return &pb.Resp{}, nil
}
```