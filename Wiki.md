##MISE tools [Management Information System Engine tools]

## Partial Development Phases
* 	Framework can perform basic sql inquiry.
* 	Split both data source’s column object and result into independent modifiable modules (prefer JSON format on data source).
* 	Framework should support Drag and drop action for create more advance inquiry.
* 	Result can be externally publish in selected format as Excel, CSV, and xml.
* 	User system role and permission granted management should be implemented.
* 	Each result should be available for calling via web-service API.
* 	Data source should be derive or filter via tag suggestion (elastic search required).
* 	Framework should handle any type of source and map into JSON format for elastic search (xml tag mapper required).  
* 	Data source’s metadata should be save, import or edit within framework (multiple source supported). 
 
## External Library (tools)
1. 	**JQuery & JQuery UI**

 Most of UI need to be interpret in framework, in addition to Smart SQL Creator which using drag and drop features of JQuery UI.
1. 	**Bootstrap 3.0**

 In order to make consistency among platform, bootstrap is the most popular front-end framework. 
1. 	**Elastic Search**

 Rapid development is key-value of this unstructured database framework. Implemented Apache Lucene and support restful API. Use case; Soundcloud, Linkedin search and suggestion.  
1. 	**Node.js**

 As an asynchronous event driven framework, Node.js is designed to build scalable network applications. Upon each connection the callback is fired, but if there is no work to be done Node is sleeping. 
1.	**Socket.io**

 Socket.io enables real-time, bi-directional communication between web clients and server. It has two parts: a client-side library that runs in the browser, and a server-side library for node.js. Both components have a nearly identical API. Like node.js, it is event-driven. Socket.IO primarily uses the Web Socket protocol with polling as a fallback option,[2] while providing the same interface. Although it can be used as simply a wrapper for Web Socket, it provides many more features, including broadcasting to multiple sockets, storing data associated with each client, and asynchronous I/O. Moreover, avoiding exploit app around with Ajax.
1. 	**Node-MySQL**

 This is a node.js driver for MySQL. It is written in JavaScript, does not require compiling, and is fully MIT licensed. Using in initial phase of development.
1. 	**Express**

 Express framework neatly create app structure within node.js gun barrel. Basically, all relative files can be embed into gateway where touched by client. But with concerning about loading performance, I decided to store other relative files on host and let app download it self (of course you can configure it latter if you brave enough).  
