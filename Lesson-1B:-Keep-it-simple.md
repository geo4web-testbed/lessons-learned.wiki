> _Users generally want things that are easy to learn and use. So keep your spatial data publication platform as simple as possible..._

#####Why?
Because different users have different expertise. So, do not bother user with specialist features, data or  in your their knowledge and skills. For example GIS-experts have more experience in editing and converting map objects, then a non-GIS-user. 

#####Intended outcome

A platform that enables to easily upload and publish spatial data sets. 

#####Possible approach
Keep complicated stuff behind the front door.
For example:

Do not ask users to fill in a coordinate reference system (CRS) if they upload a spatial data set.
Generally, the CRS can be detected from the CRS embedded in the file.

For example:

GeoJSON:

`{ "type": "FeatureCollection",`<br />
`  "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },`<br />
`  "features": [ ...`<br />

Geography Markup Language (GML):

`<gml:Polygon srsName="EPSG:4326"> ... `

Alternatively if the CRS is missing, you could more or less distract or predict the CRS based on the user profile. For example, a user from The Netherlands will most likely upload a spatial dataset having CRS [WGS'84](https://en.wikipedia.org/wiki/World_Geodetic_System#WGS84) (EPSG:4326), with coordinates between -90;+90 (lat) and -180;+180 (lon) or CRS [Rijksdriehoekstelsel](https://en.wikipedia.org/wiki/Geography_of_the_Netherlands#Statistics) with  coordinates between 0,000;300,000 (x) and 300,000;600,000 (y).


<img alt="Rijksdriehoekstelsel" src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/ae/RDbounds.png/260px-RDbounds.png" height="250px" />
<img alt="WGS'84" src="http://mapserver.org/_images/grid-degrees.png" height="250px" />


After uploading a spatial data set, 
* a coordinate transformation can be runned on the dataset, for example using PostGIS `ST_Transform(geom, 4326)` to transform geometry to CRS WGS'84.
* the dataset can be reprojected upon visualization, for example using Leaflet plugin [Proj4Leaflet](https://github.com/kartena/Proj4Leaflet) by adding <br />`'crs': {
    'type': 'name',
    'properties': {
        'name': 'urn:ogc:def:crs:EPSG::4326'
      }
    }` <br />to reproject GeoJSON-features to WGS'84.

#####How to test?
Usability testing


#####Evidence
