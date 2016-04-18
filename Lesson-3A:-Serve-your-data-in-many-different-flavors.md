> _So many developers and devices, so many flavors. Serve your data in as many flavors as possible to reach the widest possible audience._

#####Why

In most of the cases the scope of the project limits as much as possible to 1. If that's so, you should temper your expectations of adoption and make sure you leave room for future formats right from the beginning. This can be achieved by defining a good [**content-negotiation**](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation) strategy. 


#####Intended outcome
Flexibility to switch between different data flavors to serve the large set of unknown developers and devices.

#####Possible approach
Define a content-negotation strategy. 

More practically, use for example

[Accept-headers](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation#accept-header):

Request:

`POST /blog/posts`
`Accept: application/json`
`Content-Type: application/json`
`Content-Length: 57`
``
`{"title":"Hello World!","body":"This is my first post!"}`


Response:

`HTTP/1.1 201 Created
`Content-Type: application/json
`Content-Length: 65
`Connection: close
`
`{"id":"1","title":"Hello World!","body":"This is my first post!"}



[URL based content-negotation](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation#url-based-content-negotiation):






Parametrized formats:





#####How to test
...

#####Evidence
...