Welcome to the dictionary-api wiki!

Geonames Tree Logic

country: WHERE `feature code` = 'PCLI';

province: WHERE `feature code` = 'ADM1' AND `country`.`alpha2code` = `province`.`alpha2code`;

county: WHERE `feature code` = 'ADM2' AND `province`.`admin1 code` = `county`.`admin1 code`;

zone: WHERE `province`.`admin1 code` = `zone`.`admin1 code` AND `county`.`admin2 code` = `zone`.`admin2 code` AND `feature code` LIKE 'PPL%' AND `feature code` NOT IN ('PPLH', 'PPLQ', 'PPLW');

PPLH = historical place
PPLQ = Abandoned place
PPLW = destroyed place

Zip: (check link http://www.geonames.org/export/web-services.html)
Url	»	api.geonames.org/postalCodeSearch?
Result	»	returns a list of postal codes and places for the placename/postalcode query as xml document 
For the US the first returned zip code is determined using zip code area shapes, the following zip codes are based on the centroid. For all other supported countries all returned postal codes are based on centroids.

parameters for zip service call:
postalcode     
postalcode_startsWith
placename
placename_startsWith
country
countryBias
maxRows
style
operator
charset
isReduced
east,west,north,south