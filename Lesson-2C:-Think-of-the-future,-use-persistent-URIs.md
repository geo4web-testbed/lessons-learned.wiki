> _Publish data in registries at unique persistent URIs to ensure links between data sets are available, attainable and sustainable in the future._

#####Why
Using URIs, you can link to something in a unique way and therefore uniquely distinguished. You need to use stable HTTP URIs for spatial objects and datasets in order to keep the links future-proof and reliable.

#####Intended outcome
Registries, and especially the base registries, have proper uri management. Records are made available on a unique persistent uri, which enables the linking of objects within these registries to each other.

#####Possible approach
Publishing data records on unique persistent URIs requires a [URI strategy](https://github.com/geo4web-testbed/topic3/wiki/URI-Strategy). For example using the [Dutch Linked Data URI Strategy](http://www.pilod.nl/w/images/a/aa/D1-2013-09-19_Towards_a_NL_URI_Strategy.pdf):

The second phase of the testbed suggests that with the uptake in https adoption it may be wise to use HTTPS IRIs in the near future. This would specifically be the case for authentic registers.

URI:
* /id/{resource} 303 redirect to /doc/{resource}
* /doc/{resource}

Example:
[https://geo4web.apiwise.nl/gemeente/GM0307](https://geo4web.apiwise.nl/gemeente/GM0307)

![URI CBS Amersfoort](https://github.com/geo4web-testbed/lessons-learned/blob/master/URI_CBS_Amersfoort.PNG)

#####How to test
Several flavors exist but we recommend to the use Dutch URI Strategy as it was indexed by Google relatively fast.
Read more [here](http://www.slideshare.net/DimitrivanHees/crawlable-spatial-data-geo4web-research-topic-3) 

#####Evidence





