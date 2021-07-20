
### Creating a new Service
Services are created when you register the first instance for that service.
#### Registering an instance
Instances have an instance id which are in the format `serviceName:domain:port`. To register a instance, send a POST request to this endpoint with the instance's info. Instance's Info contents are listed below.
https://github.com/khai93/Luna/blob/b10f770e5cf04ded2f654d1a6b34016563df6700/src/common/instance/instance.ts#L24-L33


    POST /registry/v1/instances/{instanceId} 
    data: {
	    InstanceInfo Here
	}
