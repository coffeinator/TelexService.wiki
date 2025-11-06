# The config 
The config file has 3 parts: server, provider and logging.

|part|keyword|meaning|default|
|----|-------|-------|-------|
|server|port|The port where to listen to.|20260|
|      |maxConcurrent|Maximum count of connections handled by the server.|10|
|provider|module|Python module which is loaded to provide the service|txServiceProvider_base|
|        |WRU|Artificial WRU-id of the service|12345 txss d|
|logging|level|Loglevel for logging|INFO|

## Example
```ini
[server]
# TCP port where the server listens
port=20260
# maximum concurrent connections
maxConcurrent=10

[provider]
# python module of the service provider
module=txServiceProvider_example
# WRU ID of this service
WRU=12345 txss d

[logging]
level='INFO'
```