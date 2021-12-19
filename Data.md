_[[why-do-I-care-about-data]]_

## Engineering

_Heavy crossover with [[Software-development]]_

_[A solid definition and explanation](https://www.youtube.com/watch?v=qWru-b6m030)_


* ## Sending and Receiving data
  * [[Encoding Data]]

  * ### Data exchange Architectures
    * [[REST]]
    * Streams?
  * ### Data exchange Design Patterns

    * Stream
    _data is sent to be stored as it's observed_
      * [[Event Driven Systems]]
        * tooling
          * [[Kafka]]
          * [[Kinesis]]

    * Batch
      _data is collected and stored in batches_
      * [[DAGs]]
        * tools for DAGs
          * [[Dagster]]
          * [[Airflow]]
          * [[dbt]]


    * [[Service Oriented Architecture]]
        * microservices
     

  * ### Tools for Data exchange and manipulation 
    _these tools are mostly independent of any design pattern or philosophy_
    * [[Python libraries for data stuff]]


* ## Storing and Retrieving data
  * [[How Structured is your data?]]
  * ### Databases
    * #### Relational
      * [[Relational database theory]]
      * tooling 
        * [[Postgres]]
    * #### Unstructured and Semi structured
      _todo - seperate us into other categories!_ 
      * [[Unstructured and Semi structured database theory]]
      * tooling 
        * [[Mongo]]
        * [[Redis]]
    * #### Graph
      * [[theory]]
      * tooling 
        * [[GraphQL]]
        * [[Neo4j]]

## AnalysisXEngineering
[[What-data-scientists-wish-data-engineers-knew]]

## Analysis
### Statistics
### Visualization
* [[Data-Visualization]]
* [[d3]]

