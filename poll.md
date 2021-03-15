
## What is the role of the datamodels in the VO?

* [LM] The model is a piece of structured documentation that allows people to understand each to other when they talk about data content. VO models can be used to design protocol responses in the case of simple protocols. They can be used to provide data with an interoperable interface through a serialization mechanism.

## Do we need another way to map data on datamodels?

* [LM] For now data are mapped on models (in VOTable) by using GROUPS and UTypes. This scheme, very useful in many cases, is not able to map complex data structures this is why we need another way to do it.

## Should data annotations be considered as part of the data model specification or should they be model-agnostic?

* [LM] A data annotation scheme must allow clients to get model-compliant data representations. Having a model-agnostic annotation mechanism allows the same code to build instances of different models. This is strong argument to separate the modeling effort from annotation syntax specification.

* [LM] All models are based on a few number of patterns (class, attribute, associations...); the annotation syntax must be able to render model instances just by using these patterns.

## Does the VO need one common annotation syntax?

* [LM] There is no obligation for the mapping syntax to be unique in the VO; it is however highly desirable to get one and only one solution. This will save time and resources for the IVOA groups, the data annoters and the client developpers. Furthermore, this improves the chances for such a solution to be adopted.

## What are the annotation expectations from the client point of view?

* [LM]
  * To identify the nature of the content of the dataset
  * To get a way to build interoperable data representations
  * To be able to run a generic code extracting complex data structures.

## How to make the data annotation process affordable for data providers? 

* [LM]
  * By allowing the use of small components
  * By hidding complex modeling features (inheritance, association vs aggregation ...). 

## Do we expect TAP servers to be able to generate annotations in the future? 

* [LM] There different situations where the annotion of TAP responses can  provide a great added-value
  * Adding missing meta data such as coordinate frames
  * Restoring complex data structures (e.g. Provenance)
  * Assembling composite datasets (e.g. sources with photometric points)