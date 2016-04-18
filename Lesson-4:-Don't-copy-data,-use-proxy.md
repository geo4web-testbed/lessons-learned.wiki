> _Last but not least: DO NOT COPY DATA!_ <br /><br /> _Instead use a Linked Data Proxy approach as intermediate layer between traditional OGC web services and web developers and applications._

#####Why


#####Intended outcome


#####Possible approach
CSW, WFS, GML, iso19139, INSPIRE conventions are quite fit for being used as a base for a Linked Data Proxy approach.

ach.This linked-data-proxy-approach
To establish that intermediate layer, proxies are introduced on top of the WFS (data service)
and CSW (metadata service) so the contained resources are made available for other
communities and supporting the practices they follow.

![Linked Data Proxy Approach](https://github.com/geo4web-testbed/lessons-learned/blob/master/proxy_approach.PNG)

An essential part of the proxies is to transform between the resources, their representations
as published by the proxies and their hypermedia controls on one hand and the OGC web
service requests and response messages and formats. Transformations are usually
combined efforts of
● selection using queries
● schema transformation and
● formatserialisation.

**[Content negotiation](https://github.com/geo4web-testbed/topic3/wiki/Content-negotiation)** plays an important role in this area.




#####How to test
Most of the challenges are in how the standards (CSW, WFS, GML, iso19139, INSPIRE) are currently (poorly) implemented in various implementations 

#####Evidence