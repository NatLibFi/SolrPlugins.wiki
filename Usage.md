Put the following filter declaration into Solr schema configuration to start using the Voikko plugin:

        <fieldType name="text" class="solr.TextField" positionIncrementGap="100">
          <analyzer type="index">
            ...
            <filter class="fi.nationallibrary.ndl.solrvoikko2.VoikkoFilterFactory" expandCompounds="true" allAnalysis="true" cacheSize="10000" statsInterval="0"/>
            ...
          </analyzer>
          <analyzer type="query">
            ...
            <filter class="fi.nationallibrary.ndl.solrvoikko2.VoikkoFilterFactory" expandCompounds="true" allAnalysis="true"/>
            ...
          </analyzer>
        </fieldType>

A full real-world schema using Voikko is available at https://github.com/NatLibFi/finna-solr/blob/master/vufind/biblio/conf/schema.xml.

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