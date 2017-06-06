> _Structure your data in a way search engines understand. Use Schema.org markup._


##### Why
The transformation to the schema.org ontology is relevant since it is the vocabulary understood,
and as a result mandated, by the search engines. The scope of Schema.org is to provide an
extensive data model of objects commonly advertised on the web. Not all OGC feature types
and properties can be transformed without loss of information to schema.org. For that
reason schema.org supports extensions.

A shared markup vocabulary makes it easier for webmasters to decide on a markup schema and get the maximum benefit for their efforts. Search engines want to make it easier for people to find relevant information on the web. Markup can also enable new tools and applications that make use of the structure. [Schema.org](http://schema.org)

##### Intended outcome
Structured data including the Schema.org markup.

##### Possible approach

Step 1 is mapping features in datasets to schema.org. For example:

![Schema.org mapping](https://github.com/geo4web-testbed/lessons-learned/blob/master/schema_org_mapping.PNG)

You can find relevant Schema.org classes [here](https://github.com/geo4web-testbed/topic3/wiki/Relevant-Schema.org-classes-&-properties).

A GeoJSON to Schema.org converter is available [here](https://github.com/geo4web-testbed/topic3/tree/develop/geojson2schemaorg).

Not all OGC feature types and properties can be transformed without loss of information to schema.org. For that
reason schema.org supports [extensions](https://schema.org/docs/extension.html).

In the second phase of the testbed we observed that domain experts include meaning into encodings like BU00030002 (BU = neighbourhood, 003 = Municipality with code 003, 00300 = a District in Municipality 003, 00300002 = a Neighbourhood in District 00300). In order to ‘open up’ this information to non-domain experts and machine processors, we have to interpret the meaning again by using a grammar.

##### How to test
[Google Structured Data Testing tool](https://developers.google.com/structureddata/
testingtool/) 

![Google Structured Data Testing tool](https://github.com/geo4web-testbed/lessons-learned/blob/master/google_search_console_structured_data.PNG)

##### Evidence