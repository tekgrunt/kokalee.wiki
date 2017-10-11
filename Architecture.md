This is an evolving set of ideas. I have some of these applications already running and performing on the Pi but not everything mentioned below (yet)... there is still research and testing going on to see what will work. The following is an architecture that is evolving and mostly untested as a system yet.

The ideal system would have a web interface that served as a single login point and mediated relationships with the various applications running. For a variety of reasons we see an advantage in using a system with multiple pis.

1. Functionality is currently split amongst disjoint applications and 100% integration of all functionality under one app/database is a long ways away and maybe not even desirable.
2. Having multiple pis allows us to create a master-slave system that can also act as a stand alone system in the face of a failure. One of the key selling points for this system is redundancy and if we are going to be successful we have to have a system that is bullet proof. 

The pis will run their OSs from their SSD card but then share a SSD drive for any write operations. The SD cards have limited write cycles and I know first hand of failures caused by rolling log files, etc. Sharing the same SSD for application data also means that if one piece of hardware goes down the other machine can pick up right where the applications running on the failed machine left off.



Applications interested in:

https://pouchdb.com/
http://www.alpacajs.org/index.html
https://github.com/nolanlawson/hello-electron-with-pouchdb
http://formbuilder.readthedocs.io/en/latest/

CouchDB
Electron





The applications that I have running successfully on the pi at the time of this writing are:

RocketChat: https://rocket.chat/
Droppy: https://github.com/silverwind/droppy
KeystoneJS: http://keystonejs.com/

Along with these specific applications I also have notes and experience getting the pis to communicate using the beacon protocol over blue tooth.

