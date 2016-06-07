<!--     x         x         x         x         x         x         x      -->
The mass indexer in gsoc-hsearch uses the standardized batch processing 
architecture JSR 352. Comparing to the current mass indexer in Hibernate 
Search, it provides more clarified work flows and job roles. This clarification 
helps to avoid code confusion and makes each batch component approach maximum 
to Java standard. The work flow of this index is described in 

    $CLASSPATH/META_INF/batch-jobs/mass-index.xml.

For better understanding, here is a correspondent activity diagram:

![mass indexer work flow overview](https://raw.githubusercontent.com/mincong-h/gsoc-hsearch/master/img/diagram-massindexer-overview.png)