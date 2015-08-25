# CCIP Overview

CCIP is a proposed protocol designed to expose container and service configuration.  The container plays a passive role, providing an endpoint where interested parties can interrogate the container's characteristics, dependencies and dynamic status.

This passive role implies that CCIP is not designed to provide service discovery or central registration, but rather is a capability which, if provided, can become a vendor-neutral definition which can integrate with any service discovery technologies.

CCIP has the following salient features:

* Provides both static and dynamic information about the container.   Containers which support CCIP must allow interrogation of CCIP static parameters *before* they are instantiated, and also provide a dynamic CCIP protocol endpoint (port 1004)
* Has system-defined service characteristics which are clearly identified and cannot be repurposed.
* Has key-value service characteristics which need be agreed upon only by the service producer and consumer.  In other words.
* Optionally supports updating of dynamic characteristics.
* Allows permission interrogation to determine whether operations are permitted.

This specification defines only the JSON format which is used to interact with CCIP providers.  The method by which capabilities are defined within the container is an implementation details which is outside the scope of this specification.

## Container Configuration Model

The remainder of the specification adheres to the following configuration model:

1.  A container's definition, it's requirements, and configuration operations (hereafter simply called "configuration") are completely self-contained within the container's pre-launch image.
2.  The configuration is a complete, unambiguous description of what the container provides, what it needs, and how it functions.  No further documentation or information should be necessary in order for a competent operations staff or automated tool to completely launch the container into production. 
3.  A container's configuration is stored within the container in a vendor-independent way, and function identically regardless of the packaging, controlling interface, or platform.
4.  Management of the configuration is entirely implemented within the container and its pre-launch image, and so long as it adheres to this protocol, the details of implementation are outside the scope of this specification.
5.  The configuration may be dynamic, both available for access and optional modification during its lifetime using an exposed CCIP endpoint published by the container.
6.  The management platform must support *only* three functions: "pre-launch transient instantiation with arguments", "full instantiation with arguments", and "exposed port configuration".  CCIP does not impose any other requirements.
7.  The method by which the management platform functions are triggered may be platform or vendor dependent and is outside the scope of this specification, but should not alter or impose constraints on the container's use of this protocol.

## CCIP Requests

CCIP requests, either static or dynamic, are made using a *CCIP operator* and return a *CCIP response* which conform to the [JSON RPC 2.0 specification](http://www.jsonrpc.org/specification).

For example the standard CCIP `get-definition` operator looks like this:

    {"json-rpc": "2.0",
     "method": "1.0:get-definition"
     "id": 1}

And the response:

    {"jsonrpc": "2.0",
     "result": {
        ...
     },
     "id": 1
     }
 
Note that the `method` must always contain the version prefix:

    "method": "1.0:get-definition"

In the above, "1.0" is the CCIP version number.  Prefixing each method with a version number makes it possible for operations themselves to be tied to version semantics rather than requiring that the entire interface conform to a specific version protocol.

Errors returned will be in the range "10000" to "19999".  Errors outside of this range will be considered invalid responses.   Therefore, an error response might look like this:

    {"jsonrpc": "2.0",
     "error": {"code": -32601,
               "message": "Method does not exist"},
     "id": 1}

## CCIP Dynamic Endpoints

Dynamic endpoints are published by CCIP-compliant containers on the CCIP TCP port.   Endpoints respond to CCIP requests and respond according to the JSON-RPC protocol requirements.

## CCIP Static Endpoints

Static endpoints are used to determine the characteristics of a container *before it is instantiated*.  Because each container deployment system may operate differently, this specification assumes the following:

1.  Container deployment systems provide some means to instantiate a container using a platform command which can be executed either at a command line or via an API.  This will be called the *instantiation interface*, which operates upon an *image* which is the template for container creation.
2. CCIP requires that the instantiation interface support the passing of start-up arguments to the container, and that the container's operation can be tailored to the contents of these arguments.

When referring to the instantiation interface, we will use a command line pseudo-command such as this:

    $ instantiate <image> <arg1> ... <argn>

CCIP-compliant images must support a static operation which supports all static-compliant methods.  Methods will be invoked as follows:

    $ instantiate <image> CCIP-request '{"json rpc": "2.0" ... }'
In other words, the format of a request is identical to the dynamic format, including the required JSON-RPC "id" parameter, and the result will be returned by the container before it terminates itself.

The above static operations assume that the container will be temporarily created and destroyed, and that instantiation of a container for static queries is a lightweight operation.
