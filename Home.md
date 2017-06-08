Welcome to the ls.ext wiki!

## System overview and technical information

![System components](https://docs.google.com/drawings/d/1fnN3TmRSIy1KjEl5I6fF65v7mLwiOD24MNSUNs7_Tds/pub?w=1068&h=700)

The diagram shows the components of a default setup of the LS.ext system, and how they are connected. The different components run as docker containers in a closed network and communicate directly to ports only available internally in the docker-network, with only 3 services (ports) exposed: catalinker, patron-client and Koha.

* [[System components overview|System components overview]]
* [[Ontology|Ontology]]
* [[HTTP flows|HTTP flows]]
* [[JSON-LD PATCH|JSON-LD PATCH]]


## Development

### Quickstart

1. Install the following pre-requisites: git, make, docker, docker-compose
2. Clone the ls.ext repository ```git clone https://github.com/digibib/ls.ext.git```
2. Enter the ls.ext directory and make the project: ```cd ls.ext && make```. When the make command has executed you have built the project and all containers should be up and running.
4. To check the platform integrity, run tests with ```make test_one```

### Troobleshooting

* *Elasticsearch won't start* - Make sure your system fulfills Elasticsearch [Important System Configurations](https://www.elastic.co/guide/en/elasticsearch/reference/current/system-config.html). In particular, the default virtual mmap count is likely too low, set in linux using `sudo sysctl -w vm.max_map_count=262144`, or see [docker for Mac instructions](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html#docker-cli-run-prod-mode)
* *Koha API authentication fails* - Make sure the following sysprefs in Koha are set: `SessionRestrictionByIP` to `No` and `SessionStorage` to `Temporary files`.

### In-depth guides for individual components:

*  [[Patron-client|Development Patron-client]]
*  [[Catalinker|Catalinker]]
*  [[Services|Development Services]]

## Deployment

We at OPL use `docker-compose` both for provisioning our development machines as well as for provisioning our production servers. Updating a services is just a matter of specifying a different container image in the docker-compose configuration file and restart the service with `docker-compose up -d <service>`.


## Operations

* [[Supervision & metrics|Supervision & metrics]]
* [[Backup & restore|Backup & restore]]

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