The `HttpServer` is a `Thread` which starts the tcp server socket over which http clients are able to connect.

## Constructor
```php
new HttpServer(WebServer $server, ThreadSafeClassLoader $classLoader)
```

## Functions
There are no public functions inside this class.

## How does it work
After the `HttpServer` thread is started, the given `ThreadSafeClassLoader` will register all classes and all `HttpStatus` status codes will be registered.<br>
The `ThreadSafeClassLoader` is needed because the new thread doesn't have access to the loaded classes on the main thread.

### Starting the socket
When the thread is started, a new `stream_socket_server` is created with the address and port of the `WebServer`.

### Running the server
After the socket has started, a `while` loop is initiated. This loop will loop constantly until the thread is joined. The thread is joined when `WebServer->close()` is called.<br>
Each loop the server checks each client for requests and also checks if there are new clients that want to connect.

### Listening to clients
When a client has a request, the data of the clients socket will be read and is parsed to an `HttpRequest` using `HttpRequest::fromString($data)`.
When the request is valid, `WebClient->handleRequest(HttpRequest)` will be called.