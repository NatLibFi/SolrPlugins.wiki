These instructions are for CentOS 6, but can be adapted to other OS's.

1. Install prerequisites

        cd /etc/yum.repos.d
        wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo
        yum install malaga gcc gcc-c++ apache-maven
Log out and back in for changes to take effect.
2. Install Voikko
   
    Check for latest version from http://voikko.puimula.org/sources.html, here 3.7.1.

        cd
        wget http://www.puimula.org/voikko-sources/libvoikko/libvoikko-3.7.1.tar.gz
        tar -xzf libvoikko-3.7.1.tar.gz
        cd libvoikko-3.7.1
        ./configure
        make
        sudo make install
        sudo ln -s /usr/local/lib/libvoikko.so.1.* /usr/lib/libvoikko.so.1
        ldconfig 

3. Install dictionary
	* Download the morphoid dictionary from http://www.puimula.org/htp/testing/voikko-snapshot/
	* Unzip the package into /etc/voikko (creates /etc/voikko/2/...)

4. Compile, package and install the Java interface of libvoikko (or just download it from Maven)
   	
    	cd libvoikko-3.7.1/java
        mvn compile
    	mvn package
    	mvn install
    	
5. Compile and package the Voikko plugin

        cd SolrPlugins/Voikko
        mvn compile
        mvn package
		
6. Copy the following jar files to solr/lib
	* libvoikko.jar (created in step 4, found in target directory)
	* solrvoikko2-x.y.z-SNAPSHOT.jar (created in step 5, found in target directory)
	* jna.jar (download from https://github.com/twall/jna)
	
7. Start using the plugin with the following filter declaration in Solr schema configuration

        <filter class="fi.nationallibrary.ndl.solrvoikko2.VoikkoBaseformFilterFactory" expandCompounds="true" allAnalysis="true"/>

The following options are available for configuring the behavior of the plugin:

* minWordSize - Minimum word length to analyze. Shorter words are ignored. Default is 3.
* expandCompounds - If true, compound words are also split (e.g. term "kuohuviiniä" is analyzed to "kuohuviini" and "kuohu" + "viini". Default is false.
* minSubwordSize - Minimum split compound word length to accept. Shorter words are discarded. Default is 2.
* maxSubwordSize - Maximum split compound word length to accept. Longer words are truncated. Default is 25.
* allAnalysis - If true, all possible analysis of the word are used. Default is false meaning only the first analysis is used.
* cacheSize - Defines the number of analysis to keep in a shared cache. The cache helps avoid repeated analysis of a term. Default is 1024, but cache sizes up to hundreds of thousands could boost the performance since Voikko analysis is a relatively slow process.
* statsInterval - Defines the token interval to use when logging statistics. Default is 100000. Statistics are written in the Solr log and may help in fine-tuning the cache size. Set to 0 to disable stats.
* dictionaryPath - Path pointing to Voikko dictionaries. This path is searched before the standard locations (e.g. /etc/voikko).
Note that the package includes a small test app that can be used to display results of Voikko analysis. The test app can be run with the command

    mvn exec:java -Dexec.mainClass="fi.nationallibrary.ndl.solrvoikko2.TestApp"

It reads lines from standard input (so you can just enter words) and writes results to standard output. Press Ctrl-C and Enter to quit.