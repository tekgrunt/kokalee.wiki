New problems require new language to solve and in programming all we have are naming conventions.

The problems we are trying to solve involve mobile adhoc networks. I have searched through some of the language around graph theory and networking topology and don't like the options that are available as they relate to the infrastructure we are trying to build. As a result I have put together some ideas around how the different components of the system should be labelled and have modelled them on components of a tree.

## Trunk

The trunk is what we are calling our cloud infrastructure. It represents the central data store and and all data ultimately moves to and from here.

## Axial Node

Axial nodes represent the mobile servers. These are the raspberry Pi based servers that end user devices communicate with. You can read about the technical specifications in the [hardware](https://github.com/tekgrunt/kokalee/wiki/Hardware) section of this wiki.

## Leaf Node

A leaf node represents an instance of the mobile application that has a local data store.

## Twig 

A twig represents a device directly accessing the web application in a way that is read only or requires no local storage.

## Scion

A scion is a network extension device that increases the range of the axial node. Currently examining Ubiquity Unifi mesh networkign products for this purpose.

[[https://github.com/tekgrunt/kokalee/wiki/images/architecture/topology.png]]

The various components of this system can then be further broken down into their technical components. To learn more about the various technical components please visit the [software page](https://github.com/tekgrunt/kokalee/wiki/Software) of this wiki.

[[https://github.com/tekgrunt/kokalee/wiki/images/software/stack.png]]
