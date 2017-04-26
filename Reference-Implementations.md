Standard | Organization | Product & End Point
--- | --- | ---
CSW 2.0.2 | Florence Research Association | [GI-cat 12.0][gic-csw20]
CSW 2.0.2 | OSGeo | [pycsw 2.0][pycsw-20]
CSW 2.0.2 | ESRI | [Geoportal server][geop-csw20]
CAT 3.0 | OSGeo | [pycsw 2.0][pycsw-30]
CAT 3.0 | ESRI | [Geoportal server][geop-csw30]
GeoPackage 1.0 | Luciad | [LuciadFusion 2015 and LuciadLightspeed 2015][luciad-gpk10]
GML 3.2.1 | lat/lon | [deegree 3.4][deg-gml321]
GML 3.2.1 | Interactive Instruments | [XtraServer 4.10][xtras-gml32]
SOS 2.0 | 52North | [52North][52n-sos20]
SPS 2.0 | 52North | [52North][52n-sps20]
WCS 2.0.1 | rasdaman | [rasdaman][rasdaman-wcs20]
WCS 2.0.1 | OSGeo | [MapServer][eoxs-wcs20]
EO-WCS 1.0 | EOX IT Services GmbH | [EOxServer][eoxs-wcseo20] 
WMS 1.1.1 | lat/lon | [deegree 3.4][deg-wms111]
WMS 1.1.1 | OSGeo | [GeoServer][geos-wms111]
WMS 1.1.1 | Interactive Instruments | [XtraServer 4.10][xtras-wms11]
WMS 1.3.0 | lat/lon | [deegree 3.4][deg-wms13]
WMS 1.3.0 | OSGeo | [GeoServer][geos-wms130]
WMS 1.3.0 | Interactive Instruments | [XtraServer 4.10][xtras-wms13]
WMTS 1.0.0 | lat/lon | [deegree 3.4][deg-wmts100]
WFS 1.0.0 | lat/lon | [deegree 3.4][deg-wfs100]
WFS 1.1.0 | lat/lon | [deegree 3.4][deg-wfs110]
WFS 1.1.0 | Interactive Instruments | [XtraServer 4.10][xtras-wfs110]
WFS 2.0.0 | lat/lon | [deegree 3.4][deg-wfs20]
WFS 2.0.0 | Interactive Instruments | [XtraServer 4.10][xtras-wfs20]
WFS 2.0.0 | Avitech GmbH | [Avitech SWIM (AxL) 4.0 - WFS][avit-wfs20]

[deg-wms13]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/wms130?service=WMS&request=GetCapabilities
[deg-wms111]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/wms111?service=WMS&request=GetCapabilities
[deg-wfs100]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/wfs100?service=WFS&request=GetCapabilities
[deg-wfs110]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/wfs110?service=WFS&request=GetCapabilities
[deg-wfs20]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/wfs200?service=WFS&request=GetCapabilities
[deg-gml321]: http://cite.deegree.org/deegree-webservices-3.4-RC1/services/gml321?service=WFS&request=GetFeature&Version=2.0.0&typenames=app:Autos
[deg-wmts100]: http://cite.deegree.org/deegree-webservices-3.4-RC2/services/wmts100?service=WMTS&request=GetCapabilities

[gic-csw20]: http://23.21.100.193/gi-cat-RI/services/cswiso?service=CSW&AcceptVersions=2.0.2&request=GetCapabilities 
[luciad-gpk10]: https://demo.luciad.com/GeoPackageData/
[pycsw-20]: http://demo.pycsw.org/cite/csw?service=CSW&acceptVersions=2.0.2&request=GetCapabilities
[pycsw-30]: http://demo.pycsw.org/cite/csw?service=CSW&version=3.0.0&request=GetCapabilities
[geop-csw20]: http://gptogc.esri.com/geoportal/csw?request=GetCapabilities&service=CSW&AcceptVersions=2.0.2
[geop-csw30]:http://gptogc.esri.com/geoportal/csw3?service=CSW&version=3.0.0&request=GetCapabilities

[xtras-wfs20]: http://services.interactive-instruments.de/cite-xs-410/simpledemo/cgi-bin/cities-postgresql/wfs?request=GetCapabilities&service=wfs
[xtras-gml32]: http://services.interactive-instruments.de/cite-xs-410/simpledemo/cgi-bin/cities-postgresql/wfs?request=GetFeature&service=WFS&version=2.0.0&TYPENAMES=ci:City&COUNT=10&NAMESPACES=xmlns(ci,http://www.interactive-instruments.de/namespaces/demo/cities/4.0/cities)
[xtras-wms11]: http://services.interactive-instruments.de/cite-xs-410/cite/cgi-bin/wms/wms/wms?request=GetCapabilities&version=1.1.1
[xtras-wms13]: http://services.interactive-instruments.de/cite-xs-410/cite/cgi-bin/wms/wms/wms?request=GetCapabilities&version=1.3
[xtras-wfs110]: http://services.interactive-instruments.de/cite-xs-410/cite/cgi-bin/wfs110/wfs/wfs?request=getCapabilities&service=WFS

[52n-sos20]: http://sensorweb.demo.52north.org/52n-sos-webapp/service?service=SOS&request=GetCapabilities&AcceptVersions=2.0.0
[52n-sps20]: http://sensorweb.demo.52north.org/52n-sps-2.0/sps?request=GetCapabilities
[rasdaman-wcs20]: http://kahlua.eecs.jacobs-university.de:8080/wcs-conformance-testing?service=WCS&version=2.0.1&request=GetCapabilities
[eoxs-wcs20]: http://ows.eox.at/cite/mapserver?service=wcs&version=2.0.1&request=getcapabilities
[eoxs-wcseo20]: http://ows.eox.at/cite/eoxserver/ows?service=wcs&version=2.0.1&request=getcapabilities

[geos-wms111]: http://cite.demo.opengeo.org:8080/geoserver_wms11/wms?service=wms&request=getcapabilities&version=1.1.1
[geos-wms130]: http://cite.demo.opengeo.org:8080/geoserver_wms13/wms?service=wms&request=getcapabilities&version=1.3.0

[avit-wfs20]: https://wfst.axl.aero/AxlRest/wfs?service=WFS&version=2.0.0&request=GetCapabilities