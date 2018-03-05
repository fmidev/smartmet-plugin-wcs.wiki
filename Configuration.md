## Plugin Configuration

The table below describes the relevant attributes of main configuration.

| Attribute                | Type     | Description |
| --- | --- | --- |
| url                      | string   | The directory part of URL for WCS service. |
| languages                | string[] | Specifies supported languages. The first (or only) language specification is treated as the default one. |
| cswLanguages             | string[] | The attribute value specfies the supported languages of metadata provided in CSW  |
| ~~cswURI~~                 | ~~string~~   | ~~Scheme and authority (and path) parts of URI to a catalogue service to provides metadata for the configured datasets.~~ |
| compoundcrsURI           | string   | Specifies [CRSdefinitionResolver](http://external.opengeospatial.org/twiki_public/CRSdefinitionResolver/WebHome) URI that compine defined CRSs of a dataset dynamically into new CRS. |
| xmlGrammarPoolDump       | string   | Specifies location of file which contains Xerces-C XML grammar pool dump. |
| serializedXmlSchemas     | string   | Specifies file containing serialized XML schemas when provided. This file is used as fallback when schema resolution using locked XML grammar pool fails. |
| templateDir              | string   | Specifies directory where to look for CTPP2 format template files. |
| getCapabilitiesTemplate  | string   | Specifies CTPP2 template to use for generation of GetCapabilities XML response. |
| describeCoverageTemplate | string   | Specifies CTPP2 template to use for generation of DesctibeCoverage XML response. |
| getCoverageTemplate      | string   | Specifies CTPP2 template to use for generation of GetCoverage XML response. |
| exceptionTemplate        | string   | Specifies CTPP2 template to use for generation of XML error report.|
| ctppDumpTemplate         | string   | Specifies CTPP2 template to use for generation of debug format response. |
| dataSetDir               | string   | Specifies directory where to look for dataset configurations. |
| netcdfParamConfigPath    | string   | Specifies file containing netcdf parameter configurations. |
| supportedCRSs            | string[] | Specifies the supported 2D and 3D coordinate reference systems supported in the service. |
| Capabilities | group | The group contain ServiceIdentification and ServiceProvider metadata configurations. If the group is not defined, the elements are left out from the response. |

A main configuration may look like this:
````
url             = "/ows";
languages       = [ "eng", "fin" ];
cswLanguages    = [ "eng", "fin"];
compoundcrsURI  = "http://www.opengis.net/def/crs-compound";

xmlGrammarPoolDump = "/etc/smartmet/plugins/wcs/XMLGrammarPool.dump";
serializedXmlSchemas = "/etc/smartmet/plugins/wcs/XMLSchemas.cache";

templateDir = "/etc/smartmet/plugins/wcs/templates";
getCapabilitiesTemplate = "capabilities.c2t";
describeCoverageTemplate = "describe_coverage.c2t";
getCoverageTemplate = "get_coverage.c2t";
exceptionTemplate = "exception.c2t";
ctppDumpTemplate = "hash_dump_html.c2t";

dataSetDir = "/usr/share/smartmet/plugins/wcs/datasets";

netcdfParamConfigPath = "/usr/share/smartmet/plugins/wcs/netcdf.json";

supportedCRSs =
[
"http://www.opengis.net/def/crs/EPSG/0/4326",
"http://www.opengis.net/def/crs/EPSG/0/4258"
];

Capabilities:
{
ServiceIdentification:
{
  Title:
  {
    MultiLanguageString:
    {
      eng: "Download Service";
      fin: "Latauspalvelu";
    };
  };
  Abstract: "The download service provides access to climate data.";
  Keywords:
  {
    Keyword:
    (
      "forecast",
      "climate"
    );
    Type: "String";
  };
  ServiceType: "WCS";
  Fees: "The use of this service and the returned data is free-of-charge";
  AccessConstraints: "No access constraints.";
};
ServiceProvider:
{
  ProviderName: "Named Organization";
  ProviderSite:
  {
    href: "http://localhost";
  };
  ServiceContact:
  {                                                                                                                                                                                     
    ContactInfo:
    {
      Phone:
      {
        Voice: "";
        Facsimile: "";
      };
      Address:
      {
        DeliveryPoint: "";
        City: "";
        AdministrativeArea: "";
        PostalCode: "";
        Country: "";
        ElectronicMailAddress: "";
      };
      OnlineResource:
      {
        href: "";
      };
      ContactInstructions: "";
    };
    Role: "";
  };
};
OperationsMetadata:
{
  ExtendedCapabilities:
  {
    ExtendedCapabilities:
    {
        MetadataURL:
        {
          URL: "http://localhost/geonetwork/srv/csw?SERVICE=CSW&amp;VERSION=2.0.2&amp;REQUEST=GetCapabilities&amp;";
        };
        MediaType: "application/gml+xml";
    };
  };
};
};
````
There is also a [test configuration]( https://github.com/fmidev/smartmet-plugin-wcs/blob/master/test/base/cnf/wcs_plugin_test.conf ) in the tests.

## Dataset Configuration

The table below describes the attributes of a dataset configuration.

| Attribute         | Type     | Description |
| --- | --- | --- |
| disabled          | bool     | This parameter can be used for disabling the dataset. |
| name              | string   | A dataset name (producer) configured to Querydata Engine. |
| title             | group    | Title of the dataset showed in the Capabilities response. The title can be expressed in several languages. Possible attribute names in the group are the languages defined in the main configuration. |
| abstract          | group    | Abstract of the dataset showed in the Capabilities response. The abstract can be expressed in several languages. Possible attribute names in the group are the languages defined in the main configuration. |
| keywords          | string[] | Keywords of the dataset showed in the Capabilities response. |
| parameters        | string[] | Only the parameters defined in the array are used in the service. Every parameter is described in a separate CoverageSummary in the Capabilities response. |
| subtype           | string   | CoverageSubtype of the dataset showed in CoverageSummary. |
| dataset           | group    | Attribute values of the group are showed in the ExtendedCapabilities part of the Capabilities response in INSPIRE ExtendedCapabilities. |
| compoundcrs       | group    | The group of Compound CRS contains the coordinate reference system definitions of the dataset. Most of the datasets are 3-dimensional (Horizontal 2D and time dimention) and they require crs and temporal_crs attributes to be defined. |

### Compound CRS group configuration

| Attribute | Type | Describtion |
| --- | --- | --- |
| crs | group | Specifies the native 2D or 3D coordinate reference system of the dataset expressed in www.opengis.net HTTP-URI identifier notation. Notice that the grid lines of the dataset should follow the coordinate axes of native CRS. If grid points are not on the same line with coordinate axes the dataset is not a RectifiedGrid on the native CRS and in that case the calculation of gml:offsetVector fails. One must define "identifier" and "abbrev" string attributes into the group.|
| vertical_crs | group | Specifies vertical CRS of the dataset. Do not define the attribute if "crs" attribute value is 3D or the dataset is not 3D. One must define "identifier" and "abbrev" string attributes into the group. |
| temporal_crs | group | Specifies temporal reference of the dataset. One must define "identifier" and "abbrev" string attributes into the group. | 

A dataset configuration may look like this:
````
name = "hbm";
title:
{
  eng = "HBM forecast"; fin = "HBM ennuste";
};
abstract:
{
        eng = "HBM (HIROMB-BOOS Modelin) numerical ocean model forecast. ";
        fin = "Meriveden virtausennustedata HBM (HIROMB-BOOS Modelin).";
};
keywords = ["ocean","temperature","forecast"];
parameters = ["TemperatureSea"];
subtype = "RectifiedGridCoverage";

dataset:
{
  id = "1000567";
  uuid = "6667f5d8-041f-4b00-a55b-62980f6f78ef";
  ns = "FI";
};

compoundcrs:
{
  crs:
  {
    identifier = "http://www.opengis.net/def/crs/EPSG/0/4258";
    abbrev = "Lat Long";
  };
  vertical_crs:
  {
    identifier = "http://www.opengis.net/def/crs/EPSG/0/5715";
    abbrev = "D";
  };
  temporal_crs:
  {
    identifier="http://www.opengis.net/def/crs/OGC/0/UnixTime";
    abbrev="unix";
  };
};

````

