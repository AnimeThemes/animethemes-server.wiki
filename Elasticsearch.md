**Note:** WIP. Please contact para in the
[Discord](https://discordapp.com/invite/m9zbVyQ) for corrections or missing
information.

---

Here we will configure Elasticsearch for our application.

- [Installation](#installation)
- [Configuration](#configuration)

## Installation

Installation instructions can be found [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/install-elasticsearch.html).

**Remark:** The rest of the guide assumes that we have a running instance of Elasticsearch.

## Configuration

The elastic client allows us to configure the connection to our instance of Elasticsearch.

`ELASTIC_HOST` defines the host of the instance. By default, we assume that we are running Elasticsearch on the same machine.

`ELASTIC_PORT` defines the port that the instance is running on. By default, this port is `9200`.

`ELASTIC_SCHEME` defines the protocol used for the connection to the instance. By default, we assume `http`.

`ELASTIC_USER` defines the username of the authorized user for the instance. By default, we assume that we do not require authorization.

`ELASTIC_PASS` defines the password of the authorized user for the instance. By default, we assume that we do not require authorization.

Finally, we need to set `SCOUT_DRIVER` to `elastic`. 