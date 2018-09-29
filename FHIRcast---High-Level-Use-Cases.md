This Document
=============

### Intent
This document is a high level description of the problems FHIRcast may solve.
* *9/29 @jeremy.richardson: may should become will.  @isaac.vetter: I was trying to make this less direct.* 

### Use
Authorship is shared, but etiquette for large changes may include inline commenting/questions.  Suggested format:
* '<'initials><date>: <comment text>
 * <initials><date>: <comment response 1>

ex: 
* 9/29 @jeremy: @isaac is this a good way to manage discussions?
 * 9/29: @jeremy: @isaac to clarify, we want to get a conversation going, if we can.

The Problem
===========

The future of healthcare will see new applications that serve specific use cases.  Some of these focused applications will eventually be subsumed into EMR or other large-scale applications, or EMRs might follow other industries to a broad set of micro-services and applications.  No matter how how it goes, there is and will be a rising need for integration of small applications into provider work.  

This can be seen in Radiology where worklist applications, once embedded in PACS, have been marketed independently to separate the problems of workflow from the problems of image storage and display.

While FHIR is intended to solve some of the back-end interoperability challenges, FHIRcast will solve the issues on the front-end, at the point of diagnosis and care.

Provider context, in particular, patient context, provider identity context, and work contexts, are the core integration concept for front-end integration. 

Safety through Patient Context Synchronization
----------------------------------------------

Dr. Jones, a radiologist, is using a new PACS system with integration to reporting and EMR.  Dr. Jones is looking at a case for Mrs. Smith.  Dr. Jones gets a phone call from the ER and starts looking at Mr. Doe's images, while reporting and EMR still have Mrs. Smith open.  This presents a number of critical problems, the first being safety.  When Dr. Jones discusses the case with the ER physician, does he realize he may have been looking at information for his previous patient?

The first core problem of context synchronization can be summarized as a user story:
 
**As a physician, I would like all the applications I am using to show me information for only one patient at a time, so I don't accidentally use information about one patient to diagnose/treat another leading to mistreatment and a preventable bad outcome.**

Efficiency through shared identity and work contexts
----------------------------------------------------

After the core issue of safety, the second core problem of context synchronization is efficiency.  Often people talk about 'fewer clicks.'  *When we value fewer clicks, we should not be thinking about about the time it takes to click a button.  It's about cognitive load, mindshare, and defocused thinking.  Looking for buttons on a screen distracts from the physician's or provider's core problem, which is understanding the patient's condition, deciding on treatment, executing treatment, and communication with the patient.*

**As a physician, I would like all the applications I am using to *automatically and intuitively* show me information for only one patient at a time, so I don't have to change the patient in each application I am using.**

User Context, Single Sign On, Authorization
-------------------------------------------

**As a physician, I would like to login to one system, to prove my identity and then have all other systems use that identity to allow me access to information so I don't need to remember logins for multiple applications (I may have 10 or more).**

Work Context Synchronization
----------------------------

In modern healthcare, systems share work at a deeper level than patient synchronization.  Synchronization of work is important for efficiency, which is ultimately a core bottleneck in providing better care to patients.  Providing physicians with information relevant to their work context allows them to spend more time thinking about the patient and less time looking for information.

### Order (Accession) Context

* 9/29 @jeremy: [] Someone should fill in the text here...

### Placeholder to discuss problems similar to CDS Hooks*

* Example Use Case: 
	* An image processing AI has information about an imaging study
	* A radiologist loads the imaging study in PACS
	* The accession number for the imaging study is put into context
	* The 

3+ System/Actor Synchronization
-------------------------------

The 'babble' problem of current context synchronization in Radiology is manifested as 100s of implementation of proprietary one-way, event based solutions between two systems.  When these event driven solutions are extended for bi-directional integration, synchronziation issues like race conditions arise.  When a Radiologist wants to use more than two systems, like PACS, EMR, and reporting, the integrations end up being chained together leading to more synchronization issues, from latency to race conditions.

A 3+ system synchronization was implemented by the CCOW in the late 1990's.  While CCOW has had some success, it is not ubiquitous.

The goal: a loose coupling of best-of-breed systems.  

Ubiquity
--------

A primary goal of the solution is achievement of ubiquity within healthcare for context synchronization.  The solution should be simple and provide tools to implement that make FHIRcast easier and cheaper to implement than proprietary solutions.

Network, Device, and IT Consderations
-------------------------------------

A primary goal of the solution is the ability to solve connectivity issues in a way that is acceptable to Hospital IT while being convenient and intuitive for users.  

### Firewalls: Web and Desktop

Users will want to share context between local desktop applications and web applications running on the same computer.

This will require using an underlying technology that can safely talk to connected applications across network firewalls.

* 9/29 @jeremy.richardson: There could be a desktop sync app, which would be super simple.  This could point to a killer missing use case: As a developer I need an easy way to implement a FHIRcast client so I don't have to waste a ton of time.
 * 9/29 @jeremy.richardson: [x]? Hmmm, what is a cloud server actually required for?  My sense is we could connect a web app to a desktop sync service.  --Cross device, w/ a Web Hosted App

### Cross device: Mobile to Desktop

Users will want to share context between local desktop applications and applications running on mobile devices.  When paired, an unlocked the Apple Watch will unlock a MacBook on the same local network based on the identity of the watch.  This ability to share context across devices will be important for the Internet of Things (IoT), where healthcare providers will use a variety of devices at the same time.

### An IT Perspective

IT Administrators will want to avoid punching holes in their firewalls for direct connections from servers outside their network to clients within their network.  Some IT departments will limit any use of network servers for health information, completely.  They will want to have any infrastructure located within their firewall.  FHIRcast will support this. FHIRcast will also support cloud infrastructure to take advantage of the cost benefits of hosted solutions.  Some use cases, may require, or at least be much more efficient when setup with FHIRcast outside the firewall.

#### Firewalls
#### Desktop vs Enterprise Hub
