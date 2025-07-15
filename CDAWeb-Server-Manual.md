# Introduction
The CDAWeb HAPI server based on server-java uses CDAWeb web services to get file listings,
and then web services are used to generate CDF files when virtual variables are needed and
CDF files directly when they are not.  For example, a request for AC_H0_MFI for 2025-02-08 through 2025-02-09
will call the services to see that two CDF files can be used to service the request, and since
no virtual variables are used, the data can be read from the files directly.  A request for
AC_OR_SSC does use virtual variables, and web services are called to retrieve CDF files to
service the request.

The catalog and info requests are serviced using static files, which are kept and updated regularly
by an external process.  These files can be remote, and are currently served from the site
https://cottagesystems.com/~jbf/hapi/p/cdaweb/data/hapi/catalog.json and https://cottagesystems.com/~jbf/hapi/p/cdaweb/data/hapi/info/
The intent is the process will be migrated to be co-located with the server soon.
