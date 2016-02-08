# Installation
`Install-Package BVNetwork.Attend`

The package can be found in the [EPiServer Nuget Feed](http://nuget.episerver.com/).

# Configuration
No configuration needed to get started. 

Included in the Nuget Feed are the Event Page type, allowing you to create new events. 


# Basic concepts
An **event** is a page in Episerver CMS of the page type Event. Every event consists of event details, defining event start, event end, location, etc. Every event can have an unlimited number of **participants**, and an unlimited number of **sessions**. Each participant can attend an unlimited number of sessions. A participant can only be assigned to one event, but can be copied if the same attendee would like to attend multiple events. Each event can have multiple **scheduled messages** associated for communication with participants.

![Object model](https://raw.githubusercontent.com/BVNetwork/Attend/master/doc/img/30_BasicConcepts.png)
