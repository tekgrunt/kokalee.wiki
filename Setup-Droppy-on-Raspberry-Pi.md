The Kokalee project is currently using an open source DropBox clone called Droppy to provide file sharing capacity. To facilitate forward progress we are currently using this application in a simple way. The application is being embedded in the hoodie app via an iFrame and permissions are set to public so that if a user has the link they will be able to access Droppy. Short term access control can be managed by controlling visibility of the link within the app but we will want to tighten this up. I have not delved into it yet but on first glance it seems that Droppy has an API and I imagine we will be able to handle auth through that. Access to this application needs to have an authorization mechanism in place before this product goes live in the real world.

Details on Droppy - including config instructions - can be found on the Github page: https://github.com/silverwind/droppy

I will put the config file I have set under version control under 
```/scripts/config/Droppy```

The config file for the Droppy installation located on the Pi is:
```/opt/droppy/etc/droppy/config.json```




