# About

The main goal of this project is to speed up the terrible `Hunspell analyzer` performance especially in situation when someone wants to index big amount of data. To solve that, the project provides the standard Hunspell analyzer enhanced by cache functionality.  (Term which has already been analyzed will not be analyzed again.   It will be taken from cache.) 

Note: Caches are represented by simple hashmaps and I don't care about the cleanings. We suppose that usage of this library will be only in special situation - i.e. migrating of indexes,etc

## Installation

Because of usage of internal structures the jar file must be copied directly to `<solr_home>/server/solr-webapp/WEB-INF/`. After that please find in your `managed_schema` all definitions  of hunspell filter: 

```xml
 <filter class="solr.HunspellStemFilterFactory" dictionary="cs_CZ_ascii.dic" affix="cs_CZ_ascii.aff"
                        ignoreCase="true"/> 
```  

and replace it by following snippet of code: 

```xml
 <filter class="org.apache.lucene.analysis.hunspell.HunspellCachedStemFilterFactory" dictionary="cs_CZ_ascii.dic" affix="cs_CZ_ascii.aff"
                        ignoreCase="true"/> 
```  

and then start your indexation process. 


Ones the process is finished, change your schema back to previous version. 
