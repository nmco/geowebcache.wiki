# Introduction

The main goal of this work is to implement a blob store for [MBTiles](https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md) version 1.1. A secondary goal will be to implement all the commune machinery needed to support [SQLitle](https://www.sqlite.org/) based blob stores.

# MBTiles

[MBTiles](https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md) is a specification that describe how to store tiles in an [SQLitle](https://www.sqlite.org/) database.

The [MBTiles](https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md) specification as some limitations that we should be aware of:

* only EPSG:3857 projection is allowed
* only png and jpg formats are allowed
* a tile doesn't have an associated create date

We can rely on GeoTools `gt-mbtiles` module for reading and writing [MBTiles](https://github.com/mapbox/mbtiles-spec/blob/master/1.1/spec.md).

#SQLitle

[SQLitle](https://www.sqlite.org/) database files cannot be managed as simple files. When connections to an SQLite database are open we should not delete, move or switch the associated file. Databases files can be filled with "[empty space](https://www.sqlite.org/lang_vacuum.html)" after deleting an huge amount of data or can become fragmented after frequent inserts, updates or delete operations. 

SQLite documentation warns us against putting databases files on a shared file systems (NFS) if multiple process need access to it (which is our case). Using SQLitle based blob stores with shared storages can lead to unexpected problems.

# MBTiles