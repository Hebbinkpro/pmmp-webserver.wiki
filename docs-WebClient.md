# WebClient
The `WebClient` is a client that is connected to the server and it holds the address, port and socket from the client.

## Constructor
```php
new WebClient(WebServer $webServer, string $address, int $port, resource $socket)
```

## Functions
- `WebClient->getAddress(): string` - Get the address of the client
- `WebClient->getPort(): int` - Get the port of the client
- `WebClient->getSocket(): resource` - Get the socket
- `WebClient->close(): void` - Close the connection with the client
- `WebClient->handleRequest(HttpRequest $req): void` - Handle an `HttpRequest` send by the client
- `WebClient->getServer(): WebServer` - Get the `WebServer` the client is connected to
- `WebClient->send(string $data): void` - Send data to the client