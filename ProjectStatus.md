Time is tight and there is a lot to be done. Over the long term I see the project laid out in phases but right now the goal is to get all the pieces in place in order to make a great trade show demo.

I currently have enough hardware and components to make two finished prototypes. The one I am currently using for development is a working prototype and does not look as polished as the others will when finished (I drilled a lot of extra holes).

For software I have an instance of RocketChat and Droppy running on the devices. These two apps are setup as services and will be monitored and kept alive using Monit.

For the LED face shield I am using Python to control the LED's. Access to the face shield will be mitigated via a Flask API so that other apps running on the devices can transmit information about their status.

The big piece of software that is the base for this whole project is very much a work in progress. The backend is still a big question mark.

The main application that is being built for the hardware will be a very simple CMS. The primary function of this application is to facilitate the collection of data through the use of forms. It is desirable that eventually we get to a place where users can create and modify forms themselves but in the early days creating them for clients based on their specifications is fine.