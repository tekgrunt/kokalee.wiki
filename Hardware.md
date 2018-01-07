An axial node consists of several pieces of hardware cobbled together.

There are two Raspberry Pi's configured as server and client that both write to the same SSD. Both Pi's are connected to a D-Link router which uses DHCP reservation to make sure that the given Pi always responds on the expected IP address. One Pi is also hosting its own DNS server so that we can do some DNS-trickery and make the app respond on a given domain when running offline on an axial node. 

The server Pi uses a GPIO ribbon to control the LED panel (we have removed feedback from this panel and made all input through browser) which is the only custom piece of hardware on this project. The client/server relationship between the Pi's is mitigated over the network; however, the possibility exists that we could communicate over the GPIO pins using the control panel as a point of contact.

The client server architecture allows us to spread the computational load across multiple devices creating a more responsive system while allowing us some room to allow applications to exist in silos - this is extremely helpful in the early days while we will chasing features and not performance. The other benefit of having two machines in each device is that we can create a fail safe system. That is, if one device fails the other device can be instructed to take over hosting all applications and notify admin of impending failure while maintaining functionality. In order for this project to be successful it is going to need to be failure proof.

[[images/hardware/architectureTemplate.png]]
The images showing the internal components are one iteration behind the current build... the components are mostly the same but things are a little bit cleaner. Will update images soon.
[[images/hardware/hardware1.jpg]]
[[images/hardware/hardware2.jpg]]
[[images/hardware/hardware3.jpg]]
[[images/hardware/product1.jpg]]
[[images/hardware/product2.png]]

## Client / Server Configuration 

I would like to get the PI's setup as client and server writing to the same SSD. The article that was followed to get the initial config is here: https://www.gadgetdaily.xyz/building-a-network-of-raspberry-pis/
