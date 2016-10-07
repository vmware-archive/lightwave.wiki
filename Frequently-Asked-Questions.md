#Table of Contents
* What is Project Lightwave?
* How do I get started with Project Lightwave?
* What kind of support comes with Project Lightwave?
* How can I contribute to Project Lightwave?
* How does Project Lightwave relate to VMware’s announcement of Project Photon?
* Will VMware continue to support other container host runtime offerings on vSphere?
* What is Project Photon?
* Why is VMware creating Project Lightwave?
* Why is VMware open-sourcing Project Lightwave?


***

# Project Lightwave
## Q. What is Project Lightwave?
A. A. Project Lightwave is an open source project comprised of enterprise-grade, identity and access management services targeting critical security, governance, and compliance challenges for Cloud-Native Apps within the enterprise. Through integration with Project Photon, Project Lightwave can provide security and governance for container workloads. Project Lightwave can also serve a variety of use cases such as single sign-on, authentication, authorization and certificate authority, as well as certificate key management services across the entire infrastructure and application stack. Project Lightwave is based on a production quality code and an enterprise-grade architecture that is multi-tenant, scalable, and highly available multi master replication topology.


## Q. How do I get started with Project Lightwave?
A. You can download the latest Project Lightwave binaries and documentation including the [Getting Started Guide](https://vmware.github.io/lightwave). Project Lightwave has been validated with Project Photon and should work with most Linux container run time hosts. 

## Q. What kind of support comes with Project Lightwave?
A. Project Lightwave is a technology preview and it is supported through community efforts and direct developer engagement in the communities. Potential users of Project Lightwave should start with the [Photon microsite](http://www.vmware.com/lightwave.html).

Developers who might want the source code, including those interested in making contributions, should visit the [Project Lightwave Github repository](https://github.com/vmware/lightwave). 

## Q. How can I contribute to Project Lightwave?
A. We welcome community participation in the development of Project Lightwave and look forward to broad ecosystem engagement around the project. Getting your idea into Project Lightwave is just a [GitHub](https://vmware.github.io/lightwave) pull request away.

## Q. How does Project Lightwave relate to VMware’s announcement of Project Lightwave?
A. Project Photon is an open source, Linux container host runtime optimized for vSphere. Project Photon is extensible, lightweight, and supports the most common container formats including Docker, Rocket and Garden. Through integration between Project Photon and Project Lightwave, organizations can enforce security and governance on container workloads, for example, by ensuring only authorized containers are run on authorized hosts, by authorized users. Photon will serve as a reference implementation for much of the innovation VMware will bring to the container space, including identity and security innovations related to Project Lightwave. However, benefits of Project Lightwave do not require the use of Project Photon. We expect Lightwave to be adopted as an identity and access management technology for container management solutions regardless of the particular container-runtime OS being used.

## Q. Will VMware continue to support other container host runtime offerings on vSphere?
A. YES, VMware is committed to delivering an infrastructure for all workloads, and for vSphere to have the largest guest OS support in the industry and support customer choice. 
Toward those goals, VMware will continue to work with our technology partners to support new Guest Operating Systems and container host runtimes as they come to the market. Open-sourcing Project Lightwave will enable optimizations and enhancements for container host runtimes on VMware Platform are available as reference implementation for other container host runtimes as well.

# Project Photon
## Q. What is Project Photon?
A. Project Photon is an open source, Linux container host runtime optimized for VMware vSphere®. Project Photon is extensible, lightweight, and supports the most common container formats including Docker, Rocket and Garden. Project Photon includes a small footprint, yum-compatible, package-based lifecycle management system, and can support an rpm-ostree image-based system versioning. When used with development tools and environments such as VMware Fusion®, VMware Workstation™, HashiCorp (Vagrant and Atlas) and a production runtime environment (vSphere, VMware vCloud® Air™), Project Lightwave allows seamless migration of containers-based Apps from development to production.

## Q. Why is VMware creating Project Lightwave?
A. One of the largest hurdles for adopting Cloud-Native Apps within the enterprise is managing security challenges and
complexity associated with the shift toward microservices and container-based Apps.
The code being open-sourced as Project Lightwave already ships to thousands of VMware customers today as part of the core VMware vSphere® virtualization offering. Lightwave provides authentication and authorization across different services in the VMware software stack and has been proven reliable in demanding and large-scale enterprise environments. VMware realized the same technology used internally (Project Lightwave) could be leveraged to address the new challenges associated with Cloud-Native Application. Project Lightwave will play a central role in making containers ready for our enterprise customers, by providing critical security services and simplifying governance and compliance challenges for Cloud-Native Apps.

## Q. Why is VMware open-sourcing Project Lightwave? 
A. VMware has decided to open-source Project Lightwave to enable VMware’s container management solutions to be open and interoperable with the rest of the container ecosystem. Open-sourcing this technology also encourages a forum through which we can collaborate with other members of the container ecosystem, and collectively innovate in identity and access management. Open-sourcing Project Lightwave also guarantees that the resulting innovation is ubiquitously available to end-users regardless of where they decide to deploy containers. Project Lightwave will support multiple open standards such as OAuth, OpenID, SAML, LDAP v3, Kerberos, X.509, SASL,and WS-Trust.