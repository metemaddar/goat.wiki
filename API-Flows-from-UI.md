# On Login
1. POST: `api/v1/login/access-token`
2. POST: `api/v1/login/test-token`
3. GET: `api/v1/users/me`
4. GET: `api/v1/customizations/me`
5. GET: `api/v1/custom-data/poi`
6. GET: `api/v1/users/me/study-area`
7. GET: `api/v1/users/me/study-areas-list`
8. GET: `api/v1/scenarios`
9. GET: `api/v1/openapi.jso`
10. GET: `api/v1/pois-aois/visualization?return_type=db_geobuf`

# Calculate walking isochrones 

## After click to set center of an isochrone
1. POST: `/api/v1/isochrones/single`

```
{
   "minutes":10,
   "speed":5,
   "modus":"default",
   "n":2,
   "routing_profile":"walking_standard",
   "scenario_id":0,
   "x":11.560601495594527,
}
```
By changing colors. No data sent to API.

### Click on the road network
1. GET: `/api/v1/isochrones/network/2305/default?return_type=geobuf`

## Click on the filter items
No api requests were sent.

# Interactive network modification
## When creating a new scenario (after click on OK button to create)
1. POST: `/api/v1/scenarios`

`{"scenario_name":"Scenario 1"}`

2. GET: `/api/v1/scenarios`

## Select the "ways" under layers.
1. GET: `/api/v1/scenarios/231/way_modified/features?return_type=geojson`

## When draw a circle

Seems it is to color and identify the roads in order to draw bridges.

1. GET: `/api/v1/scenarios/231/way/features?intersect=POLYGON((11.60437360271809 48.14783258655609,11.604234155051579 48.14877723908265,11.603821170947674 48.14968557274406,11.603150521153877 48.15052268360489,11.602247978365662 48.15125640618132,11.60114822679623 48.151858548900606,11.599893529281646 48.15230597673008,11.598532103143748 48.15258149948616,11.597116267225525 48.15267453180161,11.5957004313073 48.15258149948616,11.594339005169404 48.15230597673008,11.593084307654818 48.151858548900606,11.591984556085386 48.15125640618132,11.591082013297171 48.15052268360489,11.590411363503375 48.14968557274406,11.58999837939947 48.14877723908265,11.589858931732959 48.14783258655609,11.58999837939947 48.1468879166417,11.590411363503375 48.14597953346387,11.591082013297171 48.14514234849648,11.591984556085386 48.14440853850533,11.593084307654818 48.14380630837135,11.594339005169404 48.143358806435316,11.5957004313073 48.14308323416279,11.597116267225525 48.14299018445948,11.598532103143748 48.14308323416279,11.599893529281646 48.143358806435316,11.60114822679623 48.14380630837135,11.602247978365662 48.14440853850533,11.603150521153877 48.14514234849648,11.603821170947674 48.14597953346387,11.604234155051579 48.1468879166417,11.60437360271809 48.14783258655609))&return_type=geojson`

## When the way has drawn (Before saving)
1. GET: `/api/v1/scenarios/231/way/features?intersect=POLYGON((11.576620247483541 48.125083731470625,11.576538416187995 48.12563832442089,11.57629606703215 48.12617159902763,11.575902513358155 48.12666306281713,11.575372879212992 48.12709383056398,11.574727518139841 48.1274473498184,11.573991231002818 48.127710036746834,11.573192312903686 48.12787179789018,11.572361465816956 48.12792641782892,11.571530618730227 48.12787179789018,11.570731700631093 48.127710036746834,11.569995413494071 48.1274473498184,11.56935005242092 48.12709383056398,11.568820418275758 48.12666306281713,11.568426864601761 48.12617159902763,11.568184515445916 48.12563832442089,11.56810268415037 48.125083731470625,11.568184515445916 48.12452913253213,11.568426864601761 48.12399584087234,11.568820418275758 48.123504351560996,11.56935005242092 48.12307355370913,11.569995413494071 48.12272000434973,11.570731700631093 48.122457291899536,11.571530618730227 48.12229551370305,11.572361465816956 48.12224088777603,11.573192312903686 48.12229551370305,11.573991231002818 48.122457291899536,11.574727518139841 48.12272000434973,11.575372879212992 48.12307355370913,11.575902513358155 48.123504351560996,11.57629606703215 48.12399584087234,11.576538416187995 48.12452913253213,11.576620247483541 48.125083731470625))&return_type=geojson`

### When click on save way

1. POST: `/api/v1/scenarios/231/way_modified/features`

request data: 
```
type	"FeatureCollection"
features	[ {…} ]
```
### Again select center of new isochrone
POST: `/api/v1/isochrones/single`

# Comparison between multi isochrones
## When select an area or draw a region (Isochrones>Multiple)

2. POST: `/api/v1/isochrones/multi/count-pois`

Data:
```
amenities	[…]
0	"cinema"
minutes	10
modus	"comparison"
region	[…]
0	58
region_type	"study_area"
routing_profile	"walking_standard"
scenario_id	0
speed	5
```
## When click on calculate

POST: `/api/v1/isochrones/multi/pois`

Data:
```
amenities	[…]
0	"cinema"
minutes	10
modus	"comparison"
n	2
region	[…]
0	"58"
region_type	"study_area"
routing_profile	"walking_standard"
scenario_id	231
speed	5
```

# location planning
## When we select the local accessability checkbox under Heat map tab

GET: `/api/v1/heatmap/local-accessibility?heatmap_type=heatmap_local_accessibility&heatmap_configuration={"bike_sharing":{"sensitivity":300000,"weight":1}}&modus=default&scenario_id=231&return_type=db_geobuf`

## When we select Point of interest (Draw scenario > Select Layer)
GET: `/api/v1/scenarios/231/poi_modified/features?return_type=geojson`

## When click OK while adding a POI
POST: `/api/v1/scenarios/231/poi_modified/features`


Data:
```
features	[…]
0	{…}
category	"bike_sharing"
edit_type	"n"
geom	"POINT(11.669595394847972 48.10680923155553)"
name	"New Bike Sharing"
uid	null
```

GET: `/api/v1/heatmap/local-accessibility?heatmap_type=heatmap_local_accessibility&heatmap_configuration={"bike_sharing":{"sensitivity":300000,"weight":1}}&modus=default&scenario_id=231&return_type=db_geobuf`

# Other usages
## Heatmap for population density
GET: `/api/v1/heatmap/population?modus=default&return_type=db_geobuf`

## Heatmap for accessability and population density
GET: `/api/v1/heatmap/local-accessibility?heatmap_type=heatmap_accessibility_population&heatmap_configuration={"restaurant":{"sensitivity":300000,"weight":1}}&modus=default&return_type=db_geobuf`

## Heatmap for connectivity
GET: `/api/v1/heatmap/connectivity?return_type=db_geobuf`