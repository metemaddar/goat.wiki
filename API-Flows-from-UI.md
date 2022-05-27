# On Login
1. POST: api/v1/login/access-token
2. POST: api/v1/login/test-token
3. GET: api/v1/users/me
4. GET: api/v1/customizations/me
5. GET: api/v1/custom-data/poi
6. GET: api/v1/users/me/study-area
7. GET: api/v1/users/me/study-areas-list
8. GET: api/v1/scenarios
9. GET: api/v1/openapi.jso
10. GET: api/v1/pois-aois/visualization?return_type=db_geobuf

# Calculate walking isochrones 

## After click to set center of an isochrone
1. POST: /api/v1/isochrones/single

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
1. GET: /api/v1/isochrones/network/2305/default?return_type=geobuf

## Click on the filter items
No api requests were sent.
