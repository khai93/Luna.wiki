

## Creating a new Service
Services are created when you register the first instance for that service.
#### Registering an instance
Instances have an instance id which is in the format `serviceName:domain:port`. To register an instance, send a POST request to the instance's endpoint with the instance's info. Instance's Info contents are listed [here](https://github.com/khai93/Luna/blob/b10f770e5cf04ded2f654d1a6b34016563df6700/src/common/instance/instance.ts#L24-L33).



    POST /registry/v1/instances/{instanceId} 
    Content-Type: application/json
    Body: {Instance Info Here}
  
#### Health checking instances
A Service is considered to be online if just one of its instances is OK. Luna does not check the instance's health from the server, rather depends on the instances to provide its status. This allows dynamic status changing from the client *(ex. One of its main Databases is down, shutting down the instance)*.

To send a heartbeat to the registry, send a PUT request to the instance's endpoint with the instance's info.


    PUT /registry/v1/instances/{instanceId} 
    Content-Type: application/json
    Body: {Instance Info Here}
An instance is considered DOWN if it's been 30 seconds since the last heartbeat.
