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
  crs = "http://www.opengis.net/def/crs/EPSG/0/4258";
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

