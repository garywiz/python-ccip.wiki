# Container States

Containers which conform to CCIP have three possible states:
* **Transient** (required) - The image is used to create a transient container for the sole purpose of creating a single CCIP request.
* **Active** (required) - The image is running, serving its designated function with an exposed CCIP endpoint.
* **Unconfigured** (optional) - The image is running, but providing no service.  It has an exposed CCIP endpoint which is used for further configuration before the image transitions to the **Active** state.

![](https://rawgit.com/garywiz/python-ccip/master/images/Stateflows.svg)
