## SQL VS. NoSQL Databases

#### SQL Databases 
* Primarily referred to as Relational Databases 
* Table-based databases - represent data in form of tables which consists of rows of data
* Pre-defined schema
* Vertically scalable 
* Use structured query language (SQL) for defining and manipulating data
* Are a good fit for the complex query intensive environment
* Not the best fit for hierarchical data storage
* Are the best fit for heavy-duty transactional type applications, as it is more stable and promises the atomicity as well as integrity of the data
* Excellent support 
* Emphasizes on ACID properties - (Atomicity, Consistency, Isolation and Durability)
* On a high-level, we can classify SQL databases as either open-source or close-sourced from commercial vendors

#### NoSQL Databases 
* Primarily referred to as non-relational or distributed databases
* Document-based databases - key-value pairs, graph databases or wide-column stores
* Dynamic schema for unstructured data 
* Horizontally scalable
* Queries are focused on a collection of documents. Sometimes it is also called as UnQL (Unstructured Query Language)
* Not a good fit for complex queries
* Fits better for the hierarchical data storage as it follows the key-value pair way of storing data similar to JSON data. Highly preferred for large datasets.
* For some NoSQL database you still have to rely on community support, and only limited outside experts are available for you to set up and deploy your large scale NoSQL deployments
* Follows the Brewers CAP theorem - (Consistency, Availability and Partition tolerance)
* NoSQL databases can be classified on the basis of way of storing data as graph databases, key-value store databases, document store databases, column store database and XML databases

## NoSQL Data Modeling Techniques
* NoSQL data modeling often starts from the application-specific queries as opposed to relational modeling. The main design theme is “What questions do I have?”  
* NoSQL data modeling often requires a deeper understanding of data structures and algorithms than relational database modeling does. 

###### Denormalization
* The copying of the same data into multiple documents or tables in order to simplify/optimize query processing or to fit the user’s data into a particular data model. 
* Using denormalization one can group all data that is needed to process a query in one place. This often means that for different query flows the same data will be accessed in different combinations. Hence we need to duplicate data, which increases total data volume.
* Denormalization allows one to store data in a query-friendly structure to simplify query processing.

###### Aggregates
* All major genres of NoSQL provide soft schema capabilities in one way or another.
* Soft schema allows one to form classes of entities with complex internal structures (nested entities) and to vary the structure of particular entities.

###### Application Side Joins
* Joins are often handled at design time as opposed to relational models where joins are handled at query execution time.

###### Atomic Aggregates
*  Atomic Aggregates as a data modeling technique is not a complete transactional solution, but if the store provides certain guarantees of atomicity, locks, or test-and-set instructions then Atomic Aggregates can be applicable.

###### Enumerable Keys
* Perhaps the greatest benefit of an unordered Key-Value data model is that entries can be partitioned across multiple servers by just hashing the key. 

###### Dimensionality Reduction
* Dimensionality Reduction is a technique that allows one to map multidimensional data to a Key-Value model or to other non-multidimensional models.

###### Dimensionality Reduction
* Index Table is a very straightforward technique that allows one to take advantage of indexes in stores that do not support indexes internally. 
* The idea is to create and maintain a special table with keys that follow the access pattern. For example, there is a master table that stores user accounts that can be accessed by user ID.

###### Composite Key Index
* Composite key is a very generic technique, but it is extremely beneficial when a store with ordered keys is used. 
* Composite keys in conjunction with secondary sorting allows one to build a kind of multidimensional index.

###### Aggregation with Composite Keys
* Composite keys may be used not only for indexing, but for different types of grouping.

###### Tree Aggregation
* Trees or even arbitrary graphs (with the aid of denormalization) can be modeled as a single record or document.

###### Adjacency Lists
* Adjacency Lists are a straightforward way of graph modeling – each node is modeled as an independent record that contains arrays of direct ancestors or descendants. 

###### Materialized Paths
* Materialized Paths is a technique that helps to avoid recursive traversals of tree-like structures. This technique can be considered as a kind of denormalization.
* The idea is to attribute each node by identifiers of all its parents or children, so that it is possible to determine all descendants or predecessors of the node without traversal. 

###### Nested Sets
* Nested sets is a standard technique for modeling tree-like structures. 
* The idea is to store the leafs of the tree in an array and to map each non-leaf node to a range of leafs using start and end indexes.
* This structure is pretty efficient for immutable data because it has a small memory footprint and allows one to fetch all leafs for a given node without traversals.

###### Nested Documents Flattening: Numbered Field Names
* This approach is not really scalable because query complexity grows rapidly as a function of the number of nested structures.

###### Nested Documents Flattening: Proximity Queries
* The idea is to use proximity queries that limit the acceptable distance between words in the document.
