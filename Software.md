# This page is out of date and needs to be updated

## High Level

The system that is being proposed uses low cost hardware to deploy mobile wireless intranets that allow groups of people to access web mediated experiences at the edge of the network and beyond. Basically client applications speak with a local server to read and write data from a local central store that will eventually be synced with the cloud.

The client will be a web application that once loaded through the browser can run offline and be used to record data. Once the client comes back into the WAN network the data recorded on the mobile intranet would then be synced back to the cloud. 

Eventually I would like to see this system employ device-to-device message passing and data muling (transporting hunks of data from the edge of the network directly to the cloud).

## Progressive Web Application

It turns out what we are trying to build on the client has a name and that is a progressive web application (PWA). It appears this is a very fairly active area of development with the slogan 'offline first development' and you can find a good entry point into thinking around this on http://offlinefirst.org/.

The client will be written using a framework called [http://hood.ie/](Hood.ie). This framework using PouchDB as a local data store and streamlines the process of building PWAs.

This is an evolving set of ideas. I have several applications already running and performing on the Pi but not everything mentioned below (yet)... there is still research and testing going on to see what will work but I think I have a pretty clear idea of how the pieces fit together.

The ideal system will have a web interface that serves as a single login point which mediates and provides access to the various applications running. For a variety of reasons we see an advantage in using a system with multiple pis.

*Functionality is currently split amongst disjoint applications and 100% integration of all functionality under one app/database is a long ways away and maybe not even desirable. *Having multiple pis allows us to create a master-slave system that can also act as a stand alone system in the face of a failure. One of the key selling points for this system is redundancy and if we are going to be successful we have to have a system that is failure proof (or as close to that as we can get).

The pis will run their OSs from their SSD card but then share a SSD drive for any write operations. The SD cards have limited write cycles and I know first hand of failures caused by rolling log files, etc. Sharing the same SSD for application data also means that if one piece of hardware goes down the other machine can pick up right where the applications running on the failed machine left off.

Applications interested in:

https://developers.google.com/web/fundamentals/codelabs/your-first-pwapp/

https://pouchdb.com/ http://www.alpacajs.org/index.html https://github.com/nolanlawson/hello-electron-with-pouchdb http://formbuilder.readthedocs.io/en/latest/

http://hood.ie/
https://www.codementor.io/pmbanugo/using-pouchdb-and-couchbase-in-an-offline-first-application-5pw2sxs6o
https://dzone.com/articles/ntroduction-to-offline-data-storage-and-sync-with-pouchdb-and-couchbase
https://beebole.com/blog/building-pwa-web-app-android-ios/

Good overview of a hood.ie starter app: https://www.codementor.io/pmbanugo/build-offline-smart-web-apps-with-hoodie-du1087y4l

https://medium.com/offline-camp/offline-first-resources-2acc5836e9d4

Mapping applications paired with Hood.ie
http://leafletjs.com/index.html
https://github.com/hoodiehq/hoodie-app-mapchat

*** The more I look at PWAs the more I am convinced that the Electron route is extraneous

CouchDB Electron

The applications that I have running successfully on the pi at the time of this writing are:

RocketChat: https://rocket.chat/ Droppy: https://github.com/silverwind/droppy KeystoneJS: http://keystonejs.com/

Along with these specific applications I also have notes and experience getting the pis to communicate using the beacon protocol over blue tooth.