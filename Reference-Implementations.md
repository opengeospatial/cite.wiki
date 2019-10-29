## Definition
A Reference Implementation is a fully functional, licensed copy of a tested, branded software that
has passed the test for an associated conformance class in a version of an Implementation Standard and that
is free and publicly available for testing via a web service or download (from OGC Compliance Testing Program Policies & Procedures 08-134r9).

## For how long?
About the duration and status of a Reference Implementation:
* The status is good for one year.
* The implementation needs to be retested every year and pass the test to maintain its status as Reference Implementation.

## Scope
The Reference Implementation does not need to pass all the conformance classes within the standard. In most of the cases, the Reference Implementation will pass at least the core and possibly some number of extension conformance classes.

## How many?
Multiple reference implementations can exist for an associated version of an Implementation Standard. OGC Staff after reviewing the results and checking the public interface of the software will determine if the implementation can be a reference implementation.

## Where do they live?
It is prefer that the organizations seeking reference implementation status to host the Reference Implementations on their own site. 

## How to become one?
Easy. When [applying for certification(http://www.opengeospatial.org/resource/products/registration), you click the option to become one 

## List

This is an unofficial list of OGC reference implementations. The official list of reference implementations is available at the [OGC Portal]( http://www.opengeospatial.org/resource/products/compliant). This page provides a list of well known servers that anybody can use to learn more about how a proper implementation of an OGC standard should work.

Standard | Organization | Product & End Point
--- | --- | ---
CSW 2.0.2 | Florence Research Association | [GI-cat 12.0][gic-csw20]
CSW 2.0.2 | OSGeo | [pycsw 2.0][pycsw-20]
CSW 2.0.2 | ESRI | [Geoportal server][geop-csw20]
CAT 3.0 | OSGeo | [pycsw 2.0][pycsw-30]
CAT 3.0 | ESRI | [Geoportal server][geop-csw30]
GeoPackage 1.0 | Luciad | [LuciadFusion 2015 and LuciadLightspeed 2015][luciad-gpk10]
GML 3.2.1 | lat/lon | [deegree 3.4][deg-gml321]
GML 3.2.1 | interactive instruments GmbH | [XtraServer 4.15][xtras-gml32]
SOS 2.0 | 52North | [52North][52n-sos20]
SPS 2.0 | 52North | [52North][52n-sps20]
WCS 2.0.1 | rasdaman | [rasdaman][rasdaman-wcs20]
WCS 2.0.1 | OSGeo | [MapServer][eoxs-wcs20]
EO-WCS 1.0 | EOX IT Services GmbH | [EOxServer][eoxs-wcseo20] 
WMS 1.1.1 | lat/lon | [deegree 3.4][deg-wms111]
WMS 1.1.1 | OSGeo | [GeoServer][geos-wms111]
WMS 1.1.1 | interactive instruments GmbH | [XtraServer 4.15][xtras-wms11]
WMS 1.3.0 | lat/lon | [deegree 3.4][deg-wms13]
WMS 1.3.0 | OSGeo | [GeoServer][geos-wms130]
WMS 1.3.0 | interactive instruments GmbH | [XtraServer 4.15][xtras-wms13]
WMTS 1.0.0 | lat/lon | [deegree 3.4][deg-wmts100]
WFS 1.0.0 | lat/lon | [deegree 3.4][deg-wfs100]
WFS 1.1.0 | lat/lon | [deegree 3.4][deg-wfs110]
WFS 1.1.0 | interactive instruments GmbH | [XtraServer 4.15][xtras-wfs110]
WFS 2.0.0 | lat/lon | [deegree 3.4][deg-wfs20]
WFS 2.0.0 | interactive instruments GmbH | [XtraServer 4.15][xtras-wfs20]
WFS 2.0.0 | Avitech GmbH | [Avitech SWIM (AxL) 4.0 - WFS][avit-wfs20]

[deg-wms13]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wms130?service=WMS&request=GetCapabilities
[deg-wms111]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wms111?service=WMS&request=GetCapabilities
[deg-wfs100]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wfs100?service=WFS&request=GetCapabilities
[deg-wfs110]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wfs110?service=WFS&request=GetCapabilities
[deg-wfs20]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wfs200?service=WFS&request=GetCapabilities
[deg-gml321]: http://cite.deegree.org/deegree-webservices-3.4.5/services/gml321?service=WFS&request=GetFeature&Version=2.0.0&typenames=app:Autos
[deg-wmts100]: http://cite.deegree.org/deegree-webservices-3.4.5/services/wmts100?service=WMTS&request=GetCapabilities

[gic-csw20]: http://ri.essi-lab.eu/gi-cat-RI/services/cswiso?service=CSW&version=2.0.2&request=GetCapabilities 
[luciad-gpk10]: https://demo.luciad.com/GeoPackageData/
[pycsw-20]: http://demo.pycsw.org/cite/csw?service=CSW&acceptVersions=2.0.2&request=GetCapabilities
[pycsw-30]: http://demo.pycsw.org/cite/csw?service=CSW&version=3.0.0&request=GetCapabilities
[geop-csw20]: http://gptogc.esri.com/geoportal/csw?request=GetCapabilities&service=CSW&AcceptVersions=2.0.2
[geop-csw30]:http://gptogc.esri.com/geoportal/csw3?service=CSW&version=3.0.0&request=GetCapabilities

[xtras-gml32]: https://services.interactive-instruments.de/ogc-reference-2/schema/XtraServerGetFeature.xml
[xtras-wfs20]: https://services.interactive-instruments.de/ogc-reference-2/simple/wfs?request=getcapabilities&service=wfs
[xtras-wfs110]: https://services.interactive-instruments.de/ogc-reference-2/simple110/wfs?request=getcapabilities&service=wfs
[xtras-wms13]: https://services.interactive-instruments.de/ogc-reference-2/cite/wms?request=getcapabilities&service=wms&version=1.3
[xtras-wms11]: https://services.interactive-instruments.de/ogc-reference-2/cite/wms?request=getcapabilities&service=wms&version=1.1.1 

[52n-sos20]: http://sensorweb.demo.52north.org/52n-sos-webapp/service?service=SOS&request=GetCapabilities&AcceptVersions=2.0.0
[52n-sps20]: http://sensorweb.demo.52north.org/52n-sps-2.0/sps?request=GetCapabilities
[rasdaman-wcs20]: http://kahlua.eecs.jacobs-university.de:8080/wcs-conformance-testing?service=WCS&version=2.0.1&request=GetCapabilities
[eoxs-wcs20]: http://ows.eox.at/cite/mapserver?service=wcs&version=2.0.1&request=getcapabilities
[eoxs-wcseo20]: http://ows.eox.at/cite/eoxserver/ows?service=wcs&version=2.0.1&request=getcapabilities

[geos-wms111]: http://cite.demo.opengeo.org:8080/geoserver_wms11/wms?service=wms&request=getcapabilities&version=1.1.1
[geos-wms130]: http://cite.demo.opengeo.org:8080/geoserver_wms13/wms?service=wms&request=getcapabilities&version=1.3.0

[avit-wfs20]: https://wfst.axl.aero/AxlRest/wfs?service=WFS&version=2.0.0&request=GetCapabilities