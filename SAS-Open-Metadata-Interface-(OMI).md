# SAS OMI

## Background
As part of the SAS/Connect liscence SAS provides a java API called **Open Metadata Interface** or [OMI](https://support.sas.com/documentation/cdl/en/omaref/63063/HTML/default/viewer.htm#titlepage.htm) for short.
OMI allows the reading and modification of SAS metadata through any jvm language. 

The purpose of the [sas-omi](https://github.com/tkaszuba/sas-omi) proof of concept was to see if a [Domain Specific Language](https://en.wikipedia.org/wiki/Domain-specific_language) could be created using scala and what would the performance be like compared to other dynamic languages that support [monkey patching](https://en.wikipedia.org/wiki/Monkey_patch) such as jRuby. 
