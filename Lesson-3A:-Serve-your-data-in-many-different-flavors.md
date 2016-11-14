> _So many developers and devices, so many flavors. Serve your data in as many flavors as possible to reach the widest possible audience._

#####Why

The scope of projects often limits the number of supported data formats as much as possible to 1. If that's the case, you should temper your expectations of adoption and make sure you leave room for future formats right from the beginning. This can be achieved by defining a good [**content-negotiation**](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation) strategy. 


#####Intended outcome
Flexibility to switch between different data flavors to serve the large set of unknown developers and devices.

#####Possible approach
Define a content-negotation strategy. 

More practically, use 

* [Accept-headers](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation#accept-header):<br />
The Accept header tells the server what file formats, or more correctly MIME-types, the browser is looking for. 
For example an request for a (Geo)JSON data object:<br /><br />`GET /data/object`<br />
`Accept: application/json`<br /><br />
and response:<br />`HTTP/1.1 201 Created`<br />
`Content-Type: application/json`<br /><br />

* [URL based content-negotation](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation#url-based-content-negotiation):<br />
Some clients insist to request specific media types using parameters in an URL.<br /><br />For example, <br /><br />http://definities.geostandaarden.nl/concepten/imgeo/doc/begrip/Bak<br /><br />directs to an normal HTML-page while<br /><br />http://definities.geostandaarden.nl/concepten/imgeo/doc/begrip/Bak?format=json<br /><br />will return JSON.

![Bak in JSON](https://github.com/geo4web-testbed/lessons-learned/blob/master/bak_json.PNG)

The second second phase of the testbed confirmed that the use of URL-based content negotiation should be discouraged.

#####How to test
...

#####Evidence
...