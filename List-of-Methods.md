This list gives an overview of most of the methods available for mapping. Consult the code for the most complete set, as well as any additional details. Click on a heading to go to the mapping file.

**Note: this is a work in progress**

#### [Geographic](https://github.com/OregonDigital/csv2bag/blob/master/mapping_methods/geographic.rb)

| Method Name | Authorities | Notes |
| ----------- | ----------- | ----- |
| geographic | Geonames | Will accept a ";"-separated list |
| geographic_oregon | Geonames | Same as geographic but searches limited to Oregon |
| geographic_us | Geonames | Same as geographic but searches limited to United States |
| geographic_pup | Geonames | Same as geographic, but generates "http://id.loc.gov/vocabulary/relators/pup" predicate instead |


#### [Subject](https://github.com/OregonDigital/csv2bag/blob/master/mapping_methods/subject.rb)

| Method Name | Authorities | Notes |
| ----------- | ----------- | ----- |
| subject | LCSH | Will accept a ';'-separated list |


#### [Rights](https://github.com/OregonDigital/csv2bag/blob/master/mapping_methods/rights.rb)

| Method Name | Authorities | Notes |
| ----------- | ----------- | ----- |
| rights | Creative Commons, Europeana, OpaqueNamespace | Only licenses on whitelist accepted. Will accept URI or string. |

#### [Language](https://github.com/OregonDigital/csv2bag/blob/master/mapping_methods/language.rb)

| Method Name | Authorities | Notes |
| ----------- | ----------- | ----- |
| iso_language | ISO 639-1, ISO 639-2, MARC Languages | Will accept a ';'-separated list |





