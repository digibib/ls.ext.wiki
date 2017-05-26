Welcome to the ls.ext wiki!

## System overview and technical information

![System components](https://docs.google.com/drawings/d/1fnN3TmRSIy1KjEl5I6fF65v7mLwiOD24MNSUNs7_Tds/pub?w=1068&h=700)

The diagram shows the components of a default setup of the LS.ext system, and how they are connected. The different components run as docker containers in a closed network and communicate directly to ports only available internally in the docker-network, with only 3 services (ports) exposed: catalinker, patron-client and Koha.

* [[System components overview|System components overview]]
* [[Ontology|Ontology]]
* [[HTTP flows|HTTP flows]]
* [[JSON-LD PATCH|JSON-LD PATCH]]


## Development

*  [[Quickstart|Quickstart]]
*  [[Patron-client|Development Patron-client]]
*  [[Catalinker|Catalinker]]
*  [[Services|Development Services]]

## Deployment

We at OPL use `docker-compose` both for provisioning our development machines as well as for provisioning our production servers. Updating a services is just a matter of specifying a different container image in the docker-compose configuration file and restart the service with `docker-compose up -d <service>`.


## Operations

### Supervision & Metrics

### Backup & restore

There are two databases that are vital for the systems integrity. They contain the "source of truth" for the state in the system: **MySQL** holds all the patrons, items and ciruclation data, and **Fuseki** is master for the knowledge graph representing the catalog and related metadata. Needless to say, backups of those should be performed regularly and stored in a safe place.

All databases in the system use docker volumes to persist data.

#### MySQL

Normally, we take backups by simply copying the datavolume, but in the case of MySQL, we found there is a risk of getting a corrupted backup, probably due to the large number of writes happening at any time. So to get a safe snapshot of the DB use mysqldump:

    docker exec -i koha_mysql_slave bash -c \
      'mysqldump -uroot -p$MYSQL_PASSWORD $MYSQL_DATABASE \
      --single-transaction --master-data=2 --flush-logs \
      --routines --triggers --events --hex-blob' \
      > /data/dumps/`date +%F`/koha_mysqldump_full.sql

At OPL we are running the backup against a read-only slave, as not to create additional burden on the master DB.

#### Fuseki

Backup with

    docker run --rm \
      -v <networkname>_fuseki_data:/from \
      -v $(pwd):/to \
       alpine ash -c "cd /from ; tar -cf /to/fusekidata.tar ."

Restore with

    docker stop fuseki
    docker run --rm \
      -v $(pwd):/from \
      -v <networkname>_fuseki_data:/to \
      alpine ash -c "cd /to ; tar -xf /from/fusekidata.tar" 

Replace `<networkname>` with the name of your docker-network.

#### Others

**Elasticsearch** is the search index and does not contain any data that cannot be restored, but performing a full reindex takes several hours (currently 4 for OPL), so you might consider taking backups. 

Prepare backup area (only needed the first time):

	sudo docker exec elasticsearch curl -XPUT 'localhost:9200/_snapshot/search_backup' -d '
	{
	      "type": "fs",
	      "settings": {
	          "location": "/usr/share/elasticsearch/data/backup",
	          "compress": "true" 
	      }
	}'


Take snapshot:

    sudo docker exec elasticsearch curl -XPUT 'localhost:9200/_snapshot/search_backup/snapshot_1?wait_for_completion=true'

Import snapshot into to volume (if snappshot is from a different server)

	docker run --rm \
	   -v $(pwd):/from \
	   -v <dockernetwork>_elasticsearch_data:/to \
	    alpine ash -c "cd /to/backup ; tar -xf /from/esdata.tar" 

Close index for writes

	sudo docker exec elasticsearch curl -XPOST 'localhost:9200/search/_close'

Restore

	sudo docker exec elasticsearch curl -XPOST 'localhost:9200/_snapshot/search_backup/snapshot_1/_restore'

Open index for writes again

	sudo docker exec elasticsearch curl -XPOST 'localhost:9200/search/_open'

When we are deploying upgrades that requires a full reindex (due to changes in the Elasticsearch document mappings), we perform the indexing on a staging server, and copy the data to our production server using the backup/restore commands displayed above.

* Koha Zebra index

## Customizations

### Internationalization

#### Patron-client

The user interface is fully translatable, and a check in our testing pipeline ensures that all strings are translated. We are maintaining English and Norwegian translations. Adding a third language is trivial.

#### Catalinker
 
The interface defaults to Norwegian, but English can be triggered by amending `&language=en` to the URL.

#### Remaining TODOs

* Some properties of resources are indexed with their Norwegian label (for example: the nationality of persons).
 
### De-deichmanification

If the LS.ext where to be adopted by another library, some improvements would need to be made to make certain hard-coded values and usages configurable:

* The RDF resource base URI is hard-coded to `http://data.deichman.no/`. For resources to be dereferencable, this should be made configurable to a domain under the users control.
* The ontology namespace is hard-coded to `http://data.deichman.no/ontology#`
* Some links to resources in catalinker are hardcoded to OPL domains.