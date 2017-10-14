The seeds for the idea behind this project was initially inspired by some work I did for Brinkman Forestry while still serving as the CEO of Carmanah Digital Creative. I was introduced to Erik Brinkman at the beginning of March 2017 and was asked to help them deploy an app to the App Store. I was initially told that the application was ready to go and just needed to be deployed for distribution. Time was of the essence as the company was fast approaching an upcoming board meeting, and following that their 2017 season would be starting. They found themselves in need of technical support because the developer who had initially written and sold the application to them had died of a fentanyl overdose.

The initial work I did for Brinkman was to deploy this application to the App Store. Once I had completed this task it became very clear that the application was not ready for production. Around this same time my relationship with Carmanah Digital Creative was coming to an end. I had a meeting with Erik Brinkman and offered to go forward with him as a contractor and help get the application ready for prime time. Erik agreed and we moved forward. It is worth noting that while acting as CEO for Carmanah Digital Creative I signed a non-dislcosure agreement with Brinkman Forestry but that no such agreement was initiated or signed while taking over the project as a contractor. I have lost access to the NDA that I signed with Brinkman Forestry on behalf of Carmanaf Digital Creative but am 99.9% sure that this is the template I used to create the document: http://www.ndasforfree.com/NDAS/GetBasic.html

The application that I was working on for Brinkman had an iOS client and a Parse server running on Heroku. The developer was in the middle of migrating the client side data store from Parse objects to Realm objects when he passed away. I tried to pick up the work and made some good progress but by the time I figured out that the application had a half finished migration of the client side data store we were into a field test (it was actually almost complete but some key areas of the app were still in progress). I put in a herculean effort to get the app running and out the door but there were just too many issues and I was using BuddyBuild to deploy daily patches to a team that was trying to use the application in the field. This initial field test almost completed successfully but there were some irregularities that kept us from using the data to run their payroll which was the ultimate goal of the application.

After this initial field test there was a window of work that was completed before the next opportunity to field test the application became available. I worked relentlessly over a couple of weeks and got the application sync working and also addressed a host of other issues that were present. One of the major problems in the first deployment was communicating with the team. They had a spotty satellite internet connection that made syncing the application time consuming and challenging. The limited communication also made it difficult to communicate about bugs and other issues present in the deployment. It was at this time that I started to think about creating a Raspberry Pi based server that could be deployed in the field to help them solve this problem.

In order to make sure the deployment of this second field test went as smoothly as possible I volunteered to travel to their remote location and help deploy the application and I only asked that they cover my travel expenses. Before making this trip I had proposed using a Raspberry Pi based server to mitigate the relationship between the app and the server. That is, I suggested I could setup a Raspberry Pi server, along with a router, that could be used to allow the instances of their apps to communicate with each other without a connection to the internet. 

[[https://github.com/tekgrunt/kokalee/wiki/images/history/remote.png]]

I had already suspected that their might be a larger business opportunity around the idea of a remote server and purposely never charged them for any of the work or costs associated with purchasing and assembling a Raspberry Pi based server. The following documents are the complete set of invoices and expense I charged Brinkman Forestry for.

* Invoice 1: https://github.com/tekgrunt/kokalee/wiki/docs/invoice1.pdf
* Invoice 2: https://github.com/tekgrunt/kokalee/wiki/docs/invoice2.pdf
* Travel Expenses: https://github.com/tekgrunt/kokalee/wiki/docs/expenses.pdf
* Travel Expense Receipts: https://github.com/tekgrunt/kokalee/wiki/docs/receipts.zip

I made the trip to a remote logging camp 400km north of Kitwanga (near Alaska) and worked with the team to field test the application. The test was mostly successful an we were able to use it to run their payroll. This test was performed using the Raspberry Pi server and this proved to be a huge improvement over their existing process both in time and ease. Unfortunately my time in the camp was short and the night before I was leaving the Pi picked up a new IP address which I had not had any success setting up as static... I worked late into the night to add functionality to let users add an IP address through the app interface and gave them instructions on how they could determine the IP address of the server. I left the camp and it seemed like everything was working as it should but received news a few days later that there were continuing problems with server IP (most of which I believe to be user error).

[[https://github.com/tekgrunt/kokalee/wiki/images/history/genesis.jpg]]

At this point the status of this project came into question. I continued to have communication with a project manager named John Beaton a Brinkman Forestry. I produced a detailed report for John and after delays in getting a decision from them about further work decided to sever the working relationship as to avoid any conflicts with the idea that had started to take shape in mind. My relationship with Brinkman Forestry was officially severed on September 26, 2017.

The report that I produced for Brinkman Forestry can be found at the following link and documents my findings with their software stack - it does not make mention of any of the work I did producing a Raspberry Pi based server.

Brinkman report: https://github.com/tekgrunt/kokalee/wiki/docs/report.pdf

Once I returned from this trip I started talking to people I knew in related industries that had remote working environments where internet connectivity is a challenge. The idea that I had was not related to the function of the app that Brinkan Forestry had created but was related to the challenges of non-connectivity faced by the people in these camps. The connectivity in these remote areas has not changed but people's expectation of connectivity - and the tools they use - has.

My initial idea was to create an plug-and-play communication and file sharing system with some sort of blog and admin functionality. That is, create a box that you could plug in and that without any configuration or technical expertise allow users to access through their web browsers. Just finding people and coordinating activities around camp is a real challenge without the cell or internet based tools people have become accustomed to using and having a Slack-like chat client with a few other tools for sharing information would solve a lot of problems.

[[https://github.com/tekgrunt/kokalee/wiki/images/history/camp.jpg]]

After returning from my trip to the north with Brinman Forestry I started tooling around with different configurations for a remote server platform and began researching various open source projects that could be leveraged to achieve the functionality I was after. I got a chat client called Rocket Chat and a file sharing service called Droppy running on a Raspberry Pi. Both projects are written in Node and use MongoDb on the backend.





