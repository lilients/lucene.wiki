# Install the plugin
git clone in plugins/generic - you know the drill

# Install Solr

This plugin uses Solr 6.6.0 ([documentation](https://lucene.apache.org/solr/guide/6_6)). To install Solr for the OJS plugin follow this steps:

* install Java: `sudo apt install openjdk-7-jre-headless`
* [download Solr](http://lucene.apache.org/solr/downloads.html)
* unzip it into /plugins/generic/solr/lib: `unzip -q solr-6.6.0.zip -d /plugins/generic/solr/lib`
* start Solr: `solr-6.6.0/bin/solr start`
* check if Solr is running at http://localhost:8983/solr/

# Settings

* obligatory: solr url, username, password
* optional: highlighting, autosuggest, ...