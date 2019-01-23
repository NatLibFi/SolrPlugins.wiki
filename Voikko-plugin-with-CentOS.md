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
        mkdir deps
        mvn dependency:copy-dependencies -DoutputDirectory=deps
		
6. Copy the following jar files to server/solr/lib (shared) or configset's directory
	* deps/libvoikko-*.jar
	* target/solrvoikko2-x.y.z-SNAPSHOT.jar
	* jna.jar (download from https://github.com/twall/jna)

7. Start using the plugin. See [Usage](Usage) for further details.
