These instructions are for CentOS 6, but can be adapted to other OS's.

1. Install prerequisites

        cd /etc/yum.repos.d
        wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo
        yum install malaga gcc gcc-c++ apache-maven
Log out and back in for changes to take effect.
2. Install Voikko

        cd
        wget http://downloads.sourceforge.net/project/voikko/libvoikko/3.4.1/libvoikko-3.4.1.tar.gz
        tar -xzf libvoikko-3.4.1.tar.gz
        cd libvoikko-3.4.1
        ./configure
        make
        sudo make install
        sudo ln -s /usr/local/lib/libvoikko.so.1.12.5 /usr/lib/libvoikko.so.1
        ldconfig 

3. Install dictionaries
	* Download standard, medicine and morphoid dictionaries from http://www.puimula.org/htp/testing/voikko-snapshot/
	* Unzip the packages into /etc/voikko (creates /etc/voikko/2/...)

4. Compile, package and install the Java interface of libvoikko
   	
    	cd libvoikko-3.4.1/java
        mvn compile
    	mvn package
    	mvn install
    	
5. Compile and package the Voikko plugin

        cd SolrPlugins/Voikko
        mvn compile
        mvn package
		
6. Copy the following jar files to solr/lib
	* libvoikko.jar (created in step 4, found in target directory)
	* solrvoikko-x.y.z-SNAPSHOT.jar (created in step 5, found in target directory)
	* jna.jar (download from https://github.com/twall/jna)
	
7. Start using the plugin with the following filter declaration in Solr schema configuration

        <filter class="fi.nationallibrary.ndl.solrvoikko.VoikkoBaseformFilterFactory" expandCompounds="true"/>

Note that the package includes a small test app that can be used to display results of Voikko analysis. The test app can be run with the command

    mvn exec:java -Dexec.mainClass="fi.nationallibrary.ndl.solrvoikko.TestApp"

It reads lines from standard input (so you can just enter words) and writes results to standard output. Press Ctrl-C and Enter to quit.