# Introduction
Miranda solves the "Always On" problem without requiring a highly available client by presenting an interface that is highly available and letting the underlying system stay the same.

## The Always On Problem
Today's systems need to be online 7 by 24, 365 days a year.  This requires a distributed, fault-tolerant system.  This presents a problem because creating a highly available system is expensive and time consuming.

## Enter Miranda
Miranda solves this problem by providing an interface that is fault-tolerant, while allowing the underlying system to stay the same.  It does this by accepting HTTP POST, PUT and DELETE events for it, and relaying them to the the underlying system when it is available.

* [Installing Miranda](#installing-miranda)
* [Creating a User](#creating-a-user)
* [Logging In](#logging-in)
* [Creating a Topic](#creating-a-topic)
* [Creating a Subscription](#creating-a-subscription)
* [Publishing an Event](#publishing)

# Installing Miranda
To install Miranda, you need to follow these steps:
* Get the Miranda binaries
* [Create the Miranda certificate authority](#creating-the-miranda-certificate-authority)
* [Create a certificate for each Miranda node](#creating-a-node-certificate)
* [Create the admin user](#creating-the-admin-user)

