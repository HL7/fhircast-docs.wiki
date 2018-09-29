Fhircast Use cases
=============

### Intent
This document is a description of the use cases FHIRcast should solve.

Integration of specialized applications into a clinician's workflow is important. Maintaining context between multiple systems or applications used by a clinician decreases mistakes.

For many production use-cases, the core integration concepts include user and patient context.

Safety through Patient Context Synchronization
----------------------------------------------

The first core problem of context synchronization can be summarized as a user story:
 
Story: **As a physician, I would like all the applications I am using to show me information for only one patient at a time, so I don't accidentally use information about one patient to diagnose/treat another leading to mistreatment and a preventable bad outcome.**

Dr. Jones, a radiologist, is using a new PACS system with integration to reporting and EHR.  Dr. Jones is looking at a case for Janet.  Dr. Jones gets a phone call from the ER and starts looking at Samuel's images, while reporting and EMR still have Janet open. This presents a number of critical problems, the first being safety.  When Dr. Jones discusses the case with the ER physician, does Dr. Jones realize she may have been looking at information for her previous patient?


Efficiency through shared identity and work contexts
----------------------------------------------------

Story: **As a physician, I would like all the applications I am using to *automatically and intuitively* show me only information about what I'm working on. I don't want to change the context in each application I am using.**

After the core issue of safety, the second core problem of context synchronization is efficiency.  Achieving "few clicks" is really about lessening cognitive load, mindshare, and defocused thinking.  Looking for buttons on a screen distracts from the provider's core problem, which is understanding the patient's condition, deciding on treatment, caring, and communicating with the patient.*



User Context, Single Sign-On, Authorization
-------------------------------------------

Story: **As a physician, I would like to login to one system, to prove my identity and then have all other systems use that identity to allow me access to information so I don't need to remember logins for multiple applications.**

Single sign-on is a basic, widely supported improvement in any user's workflow across multiple applications. Users with multiple accounts and especially, additional credentials, decreases security. 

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
