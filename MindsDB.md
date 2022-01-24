This page describes the experience in installing and interface with Superset

### References:

User installation and usage guide:

https://docs.mindsdb.com/integrations/MindsDBSageContainer/

We use MindsDB docker (https://hub.docker.com/r/mindsdb/mindsdb) to run MindsDB. MindsDB is continuously evolving software, and new versions of MindsDB are released quite frequently. Be cautious when using the latest version since it may have issues/bugs in them.

We used version 2.57.0.

### Pulling Docker

`docker pull mindsdb/mindsdb:2.57.0`

### Running Docker

`docker run -p 47334:47334 -p47335:47335 --net=superset_default mindsdb/mindsdb:2.57.0`

### Open MindsDB Web GUI

http://localhost:47334/
