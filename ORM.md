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
