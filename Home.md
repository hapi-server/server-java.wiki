# Introduction 

There are presently four or more different Java server implementations. It would be useful to have a framework which handles the "HAPI parts" of the server, such as input validation and data handling, so that those setting up servers can focus on the data sources feeding into the server.

This will be a Java servlet which implements the HAPI protocol (version 3.1), using plugins written and maintained by the data steward. How these plugins connect will be documented below, and may evolve as the server matures, but the intent is that plugins for the Python server might also be used with this server implementation.

Much of this is inspired by the lessons learned implementing Das2Servers, where a perl script would hand off control to a reader, which would generate a stream of data on stdout which would go through the server and then out to the client. The Das2Server would perform additional operations, such as data reduction, before sending out the stream to the client. The state-of-the-art Das2Server is implemented in Python and provides caches of reduced data. The HAPI server has similarities, except that subsetting and formatting must be done to service the request.

This will provide a number of features which the other implementations may be missing. The mature HAPI server will handle input validation, protecting the server from hostile attacks. It may provide caching of data when the readers are slow, and also validate that reader responses are correct. Readers should be allowed to be sloppy, so that boilerplate code for subsetting needn't appear in each reader.

Last, we intend to support use with Docker containers, so that it can be set up easily at such sites. A war file will be the initial target and Docker container will be provided later.

# Getting Started
This code can be cloned and compiled against a server such as Apache Tomcat, version 8.0 and up.  The server will initially have one dataset, intended to give a simple way to check that everything is running properly.

The server has one variable which configures it, hapi_home.  This will be the name of a web-process-writable directory where the configuration is stored, along with computed and cached responses.  Here is /tmp/jbf-hapi-server/:

~~~~~
spot9> ls /tmp/jbf-hapi-server/
about.json  capabilities.json  catalog.json  config  data  info

spot9> ls /tmp/jbf-hapi-server/config/
catalog.json  config.json
~~~~~

## config/catalog.json
This is the configuration for the catalog.  This may be just the contents that should be sent when a catalog request is made.  When the server is started and the first catalog request is made, this file time is compared to catalog.json in the main directory and updates will be incorporated into the server.  For example, if the json is misformatted, the server will ignore the updates until the json parses.

The file can also refer to a program which is run to produce the catalog response.
~~~~~
{
    "HAPI": "3.0",
    "source": "spawn",
    "command": "/home/jbf/ct/hapi/git/server-java/SSCWebServer/src/SSCWebRecordSource.sh catalog"
}
~~~~~
This program will be run any time the file time on the cached response.  So to cause the program to rerun and update the cache file, simply touch the file to update its timestamp:
~~~~~
touch config/catalog.json
~~~~~
and then reload the page.

# info responses
Info responses are also either 