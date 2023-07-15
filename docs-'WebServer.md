# WebServer
This is the main class of the virion. By creating a new instance of `WebServer` you can start the server, add routes and stop the server.<br>
Before you start creating the web server you have to register your plugin.

## Registration
Before you create the instance of `WebServer` you have to register the `PluginBase` of your plugin.
```php
use Hebbinkpro\WebServer\WebServer;

WebServer::register($yourPluginBase);
```
By registering your plugin, the web server can use the logger of the plugin to send messages and it will register all library paths to the class loader. The classloader will later be used by the `HttpServer` to load all classes in the new `Thread` that will be created. 

## Creation
For creating the `WebServer`, you need an address, port and router.
- `string $address` the address is the address the server will start on, the default value is `127.0.0.1`(localhost) and should (most of the time) not be changed.
- `int $port` the port of the server, the default value is `3000`. You can change this value to any free port on your server. 
- `Router $router` the router used by the server. When no router is given, the server will create it's own router. You can get the router from the server by calling `WebServer->getRouter()`.
The code will look something like this:
```php
use Hebbinkpro\WebServer\WebServer;

WebServer::register($yourPluginBase);

$address = "127.0.0.1";
$port = 3000;
$webServer = new WebServer($address, $port);
```

## Functions
- `WebServer->getAddress(): string` - Get the address of the server
- `WebServer->getPort(): int` - Get the port of the server
- `WebServer->getRouter(): Router` - Get the router of the server
- `WebServer->start(): void` - Start the server
- `WebServer->isStarted(): bool` - Get if the server is started
- `WebServer->close(): void` - Stop the server
