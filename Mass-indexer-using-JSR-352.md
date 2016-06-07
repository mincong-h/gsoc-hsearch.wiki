<!--     x         x         x         x         x         x         x      -->
The mass indexer in gsoc-hsearch uses the standardized batch processing 
architecture JSR 352. Comparing to the current mass indexer in Hibernate 
Search, it provides more clarified work flows and job roles. This clarification 
helps to avoid code confusion and makes each batch component approach maximum 
to Java standard. The work flow of this index is described in 

    $CLASSPATH/META_INF/batch-jobs/mass-index.xml.

For better understanding, here is a correspondent activity diagram:

![mass indexer work flow overview][diagram-1]


## Chunk processing

<!--     x         x         x         x         x         x         x      -->
Inside the chunk `ProduceLuceneDoc`, there're many classes having different 
roles but work together under the batch runtime. These classes are : 

*  `LucenePartitionMapper`, which provides a partition plan to the batch 
   runtime. So the number of partition is controlled by the mapper. There's
   only one mapper in the step.
*  `LucenePartitionReducer`, which is not used for instance.
*  `LucenePartitionCollector`, which collects progress info from the 
   `StepContext`, then gives them to anaylzer to further analyses. There're as 
   much collectors as the number of partitions.
*  `LucenePartitionAnalyzer`, which analyses (summarise) the collected progress
   info from different partitions.
*  `BatchItemReader`, which reads the IDs from `IndexingContext`
*  `BatchItemProcessor`, which process the IDs into `AddLuceneWork`
*  `BatchItemWriter`, which executes the `AddLuceneWork`s accumulated previously.

[diagram-1]: https://raw.githubusercontent.com/mincong-h/gsoc-hsearch/master/img/diagram-massindexer-overview.png