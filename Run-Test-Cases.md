_Only for dreyfus test to support index purge._

# Configurate and Start couchdb
## Add dreyfus into couchdb
read the links.  
<https://github.com/cloudant/hastings/wiki/Introduce-GeoSpatial-Index-To-CouchDB>  
and  
<https://gist.github.com/rnewson/bdb8e84dcd56beb533b1>  
and  
<https://cloudant.com/blog/enable-full-text-search-in-apache-couchdb/#.WB9FOZNS1-U>.  
A new document will be write later.  

## Start `couchdb` 
Start `couchdb` based on branch `45918-pluggable-storage-engines`.
```
dev/run --admin=foo:bar
```

# Start clouseau
Start `clouseau` based on branch `68280_clouseau_for_clustered_purge`
```
mvn scala:run -Dlauncher=clouseau1
```

# Run test cases
## Start console in couchdb
```
dev/remsh
```
## Compile the test code
```
(node1@127.0.0.1)1> c("src/dreyfus/test/dreyfus_purge_test.erl").
{ok,dreyfus_purge_test}
```
## Run the test cases
```
(node1@127.0.0.1)2> dreyfus_purge_test:test_purge_single().
ok
(node1@127.0.0.1)3> dreyfus_purge_test:test_purge_multiple().
ok
(node1@127.0.0.1)4> dreyfus_purge_test:test_purge_multiple2().
ok
(node1@127.0.0.1)5> dreyfus_purge_test:test_purge_conflict().
ok
(node1@127.0.0.1)6> dreyfus_purge_test:test_purge_update().
ok
```
or  
```
(node1@127.0.0.1)7> dreyfus_purge_test:test_all().
ok
```
All the method return `ok` means passed.  