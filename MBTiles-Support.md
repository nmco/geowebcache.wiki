# Introduction

MBtiles is a specification that describe how to store tiles in an SQLite database, this will allow us to store many tiles in a single SQLite file avoiding us file systems headaches: 
https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md.

We can rely on GeoTools gt-mbtiles module for reading and writing MBTiles, this way most of the work of implementing this blobstore will be managing SQLite connections and SQLite files.

SQLite files cannot be managed as simple files. When connections to an SQLite database are open we should not delete, move or switch the associated file. Databases files can be filled with "empty space" after deleting an huge amount of data or can become fragmented after frequent inserts, updates or delete operations. 

SQLite documentation warns us against putting databases files on a shared file system if multiple process need access to it (which is our
case). Unless we can rely on a distributed lock mechanism SQLite databases files should not be used with shared stores.

# MBTiles