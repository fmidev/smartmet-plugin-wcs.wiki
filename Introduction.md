## Overview
WCS plugin of SmartMet Server project main target is to implement WCS (Web Coverage Service) interface standard specified in the documents at [the OGC Pages](http://www.opengeospatial.org/standards/wcs). The project takes [INSPIRE requirements](http://inspire.ec.europa.eu/inspire-implementing-rules/51763) into account in the implementation. Initial code is made by following [Technical Guidance for the implementation of INSPIRE Download Services using Web Coverage Service](https://ies-svn.jrc.ec.europa.eu/attachments/download/1838/TechnicalGuidance_Download_Services_WCS_v1.0rc2.pdf) document and OGC WCS 2.0 requirements. The project will continue towards next WCS version(s).

### Interface supports
- GetCapabilities, DescribeCoverage and GetCoverage operations are available by using KVP/GET or XML/POST request.
- Language and version negotiation.
- GetCoverage supports [NetCDF](http://www.unidata.ucar.edu/software/netcdf/docs/) response with very light implementation by following [NetCDF CF Metadata Conventions v1.6](http://cfconventions.org/).
- ExceptionReport is returned in XML format.
- GetCoverage operation supports Slicing and Trimming for x, y, z and t axes (with nearest grid line selection and fixed axis naming).