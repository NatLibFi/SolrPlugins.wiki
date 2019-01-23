These instructions are for Ubuntu, but can be adapted to other OS's.

1. Install prerequisites

        sudo apt-get install maven

2. Install Voikko
   
        sudo apt-get install libvoikko-dev

3. Install dictionary
	* Download the morphoid dictionary from https://www.puimula.org/htp/testing/voikko-snapshot-v5/
	* Unzip the package into /etc/voikko (creates /etc/voikko/5/...)

4. Compile and package the Voikko plugin

        cd SolrPlugins/Voikko
        mvn compile
        mvn package
        mkdir deps
        mvn dependency:copy-dependencies -DoutputDirectory=deps
		
5. Copy the following jar files to server/solr/lib (shared) or configset's directory
	* deps/libvoikko-*.jar
	* target/solrvoikko2-x.y.z-SNAPSHOT.jar
	* jna.jar (download from https://github.com/twall/jna)
	
7. Start using the plugin. See [Usage](Usage) for further details.
