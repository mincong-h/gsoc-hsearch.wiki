<!--     x         x         x         x         x         x         x      -->
The mass indexer in gsoc-hsearch uses the standardized batch processing 
architecture JSR 352. Comparing to the current mass indexer in Hibernate 
Search, it provides more clarified work flows and job roles. This clarification 
helps to avoid code confusion and makes each batch component approach maximum 
to Java standard. The work flow of this index is described in 

    $US/src/main/resources/META_INF/batch-jobs/mass-index.xml.

For better understanding, here is a correspondent activity diagram:

![mass indexer work flow overview][diagram-1]


## Chunk processing

Inside the chunk `ProduceLuceneDoc`, there're many classes having different 
roles but work together under the batch runtime. These classes are : 

Class | Scope
:--- | :---
`LucenePartitionMapper` | Step
`LucenePartitionAnalyzer` | Step
`LucenePartitionReducer` | Step
`LucenePartitionCollector` | Partition
`BatchItemReader` | Partition
`BatchItemProcessor` | Partition
`BatchItemWriter` | Partition

There’re 1 reader, 1 processor, 1 writer, 1 step context and 1 collector inside
a chunk. The entities are obtained using their IDs via JPA criteria builder, 
then they are used to build lucene work. Item-reading and processing repeats N 
times, then writer writes the N items together. In our case, the analyzer is
similar to the Monitor. It summarize the written items.

![mass indexer inside the chunk][diagram-2]


## Import the database using csv

_TODO: I can't upload the CSV for instance. My WiFi is not stable and the file
is too big in this case (400MB+)_ 😢 

## How to run

You can open the application under Eclipse and run it in WildFly. The job can
be launched via your browser : 

    http://localhost:8080/us-address/batch

It calls the session bean `BatchSession` to do it. And the index progress will
be shown in the Eclipse console.

[diagram-1]: https://raw.githubusercontent.com/mincong-h/gsoc-hsearch/master/img/diagram-massindexer-overview.png
[diagram-2]: https://raw.githubusercontent.com/mincong-h/gsoc-hsearch/master/img/diagram-massindexer-chunk.png