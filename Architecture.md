New problems require new language to solve and in programming all we have are naming conventions.

The problems we are trying to solve involve mobile adhoc networks. I have searched through some of the language around graph theory and networking topology and don't like the options that are available as they relate to the infrastructure we are trying to build. As a result I have put together some ideas around how the different components of the system should be labelled and have modelled them on components of a tree.

## Trunk

The trunk is what we are calling our cloud infrastructure. It represents the central 

## Axial Node

Axial nodes represent the mobile servers.

## Leaf Node

A leaf node represents an instance of the mobile application. A leaf node does not represent a mobile device accessing the application.

## Twig 

A twig represents the direct access of the web application through an internet browser.

## Scion

A scion is a network extension device. There are a variety of technologies that can be used to fill this role and I have not decided in the technology yet but Ubuiquity has some promising low cost devices for this role.

[[https://github.com/tekgrunt/kokalee/wiki/images/architecture/topology.png]]