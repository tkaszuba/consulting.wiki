# SAS OMI

## Background
As part of the SAS/Connect liscence SAS provides a java API called **Open Metadata Interface** or [OMI](https://support.sas.com/documentation/cdl/en/omaref/63063/HTML/default/viewer.htm#titlepage.htm) for short.
OMI allows the reading and modification of SAS metadata through any jvm language. 

The purpose of the [sas-omi](https://github.com/tkaszuba/sas-omi) proof of concept was to see if a [Domain Specific Language](https://en.wikipedia.org/wiki/Domain-specific_language) could be created using scala to manipulate sas metadata and what would the performance be like compared to other dynamic languages that support [monkey patching](https://en.wikipedia.org/wiki/Monkey_patch) such as jRuby. 

## Implementation
### OMI libraries
SAS OMI libraries were wrapped so that they could be seamlessly built with sbt. The required OMI libraries are:
* sas.core.jar
* sas.entities.jar
* sas.oma.joma.jar
* sas.oma.omi.jar
* sas.security.sspi.jar
* sas.svc.connection.jar
### Connection
Connection to the SAS metadata server is done by using a [ConnectionFactoryManager](http://support.sas.com/rnd/javadoc/94/Foundation/com/sas/services/connection/package-summary.html). In the checked in code a utility class was used to manage the connection.
### Monkey Patching
Monkey Patching in Scala is done with the [Dynamic](https://www.scala-lang.org/api/current/scala/Dynamic.html) trait. The [object_extender](https://github.com/tkaszuba/sas-omi/blob/master/omi/object_extender.scala) singleton defines several dynamic operations on the OMI libraries like:
* GotMethod
* HasMethod
* IsaMethod
* EachMethod
* GetMethod

An implicit class is used to automatically bind these methods so that shorthand DSL commands can be performed directly on the metadata repository by the [omi](https://github.com/tkaszuba/sas-omi/blob/master/omi/omi.scala) object. Like so:
```scala
val repo = use("TEST_REPO")

repo.got.something2
repo.has.something3
repo.get.Job(s"@Name = 'test job'")
```
The methods _something2_, _something3_ and _Job_ are dynamically added (monkey patched) to the repo object. Monkey patching is done directly on the java [Object](https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html) class but it could very well be done on a more specific java interface such as [MdObjectBase](https://support.sas.com/rnd/javadoc/94/metadata/com/sas/metadata/remote/MdObjectBase.html)

#### Learning materials
A good introduction to Dynamic typing in Scala is [here](http://hacking-scala.org/post/49051516694/introduction-to-type-dynamic). If your background is in Ruby and are more used to [method_missing](https://www.leighhalliday.com/ruby-metaprogramming-method-missing) then this is a good [intro](https://www.tapad.com/news/engineering-blog/scala-for-rubyists).

## Conclusion
Monkey Patching in scala is straightforward and very easy to work with. It feels more thought through than in ruby where monkey_patching can be very dangerous since it can overload existing methods. The ability to also override operators make scala a natural choice for DSL applications.  

Performance wise the scala solution had a tenfold increase in speed when reading metadata as compared to the jRuby 1.9.3. It seems that monkey patching in jRuby is a very expensive operation. These issues might be resolved with the newest version of jRuby but either way if performance is a factor and monkey patching is required I would stay clear of jRuby.  
