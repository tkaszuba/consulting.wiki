# Background
During any serious Enterprise Application development sooner or later it become clear that some sort of integration testing is required to proceed in a sane, stable way. Pentaho provides many examples of how to write unit tests but since they use mocking they aren't very useful for true integration tests. During a recent project it was necessary to integrate PDI with spring boot so that true integration testing could be performed. 

# Integration
There are several ways to integrate Pentaho with Spring. 

## Embedding
The first attempt at integration was to embed it with spring natively. This seemed like a good idea at the time but it turned out this was a lost cause. 

### Singletons
The major reason being is that PDI libraries use a lot of pure java singletons and as everyone knows Spring hates pure java singletons because they can't be managed within a configuration context. To embed PDI it was necessary to rewrite a lot of the core PDI code making the classes non static. 

### Environment variables
PDI variable expansion uses environment variables in the background. For a unit test, it means that tests can't be run in parallel. Not sure why the developers decided to go this route but since the code is rather old I am guessing that it was a choice of convenience at the time.

### Library dependencies
Embedding PDI requires libraries to be included in the POM. This will grow the POM exponentially as PDI is a very big product. Another downside is that if a library is missed and certain functionality is required in the future it won't be known, so a good precaution is to include everything, which creates collisions with some of the same libraries in spring.

### Load time
PDI uses Karaf to manage plugin and library loading which greatly increases the startup time. Embedding PDI means that this facility is unavailable greatly slowing the startup time.  

## Microservices
The good news is that there is an easy solution to the above problems. PDI comes with a built in REST API microservice running on a jetty web server called [Carte](https://help.pentaho.com/Documentation/8.1/Developer_Center/REST_API/Carte).