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

https://medium.com/offline-camp/offline-first-resources-2acc5836e9d4

*** The more I look at PWAs the more I am convinced that the Electron route is extraneous

CouchDB Electron

The applications that I have running successfully on the pi at the time of this writing are:

RocketChat: https://rocket.chat/ Droppy: https://github.com/silverwind/droppy KeystoneJS: http://keystonejs.com/

Along with these specific applications I also have notes and experience getting the pis to communicate using the beacon protocol over blue tooth.