The portal only support property data of 5 boroughs of New York City. The portal would use the backend API (https://ds.redq.com/property/Help/Api/GET-api-physicaldata-nyc-propertyBBL-GeneralInformation_addresscleanup) to load the property data. The backend api would query the property master database. The original data sources of property master database are New York City Assessment file and Pluto file.

## Assessment file
*  Description: Assessment file is a MDB database file that lists the assessed value of every property, which updated annually by the Department of Finance. 
*  Download Link: http://www1.nyc.gov/site/finance/taxes/property-assessments.page
*  The data contains the property key, property market values, assessed values, property descriptive information. The detail description: http://www1.nyc.gov/assets/finance/downloads/tar/tarfieldcodes.pdf
*  How to use? 
   1. Download the assessment MDB file and import to database
   2. Update the data in assessment data table
*  the simple data structure:
```json
  {
    "BBLE": "sample string 1",
    "TaxClass": "sample string 2",
    "LotFrontage": 1.1,
    "LotDepth": 1.1,
    "LotArea": 1,
    "BuildingClassCode": "sample string 3",
    "BuildingClass": "sample string 4",
    "BuildingFrontage": 1.1,
    "BuildingDepth": 1.1,
    "Stories": 1.1,
    "NumberOfBuildingsOnLot": 1.1,
    "BuildingGrossArea": 1,
    "BuiltFAR": 1.1,
    "MaxResidentialFAR": 1.1,
    "YearBuilt": 1,
    "Borough": "sample string 5",
    "Block": 1,
    "Lot": 1,
    "StreetNumber": "sample string 6",
    "StreetName": "sample string 7",
    "ZipCode": "sample string 8",
    "NTA": "sample string 9",
    "Zoning": "sample string 10",
    "UnitNumber": "sample string 11",
    "East": 1,
    "North": 1,
    "Longitude": 1.0,
    "Latitude": 1.0
  }
```
## PLUTO file
The geographic data in property master database is from PLUTO file, which is Extensive land use and geographic data at the tax lot level and contains more than seventy fields derived from data maintained by city agencies.
For detail please see: https://github.com/StevenWuRedQ/EmailExtractor/wiki/Data-Source




