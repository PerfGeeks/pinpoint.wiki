### CallSelfController
1. Calls self for /getCurrentTimestamp over HTTP
2. Calls self for /httpclient4/getGeoCode over HTTP
3. Calls self for /httpclient4/getTwitterUrlCount over HTTP


### HttpClient4Controller
1. HTTP GET to http://maps.googleapis.com/maps/api/geocode/json
2. HTTP GET to http://urls.api.twitter.com/1/urls/count/json
3. HTTP POST to http://urls.api.twitter.com/1/urls/count.json

### SimpleController
1. /getCurrentTimeStamp Returns the server's current timestamp
2. /sleep3 Call that takes 3 seconds to complete
3. /sleep5 Call that takes 5 seconds to complete
4. /sleep7 Call that takes 7 seconds to complete

### StressController
1. /consumeCPU call that consumes a lot of cpu time
2. /consumeMemory call that consumes some memory that may trigger a few garbage collections
3. /consumeMemoryLarge call that consumes a large amount of memory that will most likely trigger multiple garbage collections

## Upcoming Features to be added for testing pinpoint transaction capabilities
1. Apache HttpClient3Controller
2. MySQL, Oracle, MSSQL, CUBRID, DBCP
3. iBATIS, MyBatis
4. Arcus, Memcached, Redis

