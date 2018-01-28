Several application installation mechanisms exist for Subutai including Blueprints. Blueprints install, update, and keep applications operating optimally in P2P Environments.

Blueprints encapsulate users from the details of application installation and maintenance. Instead of wasting time and energy on figuring out how to install and maintain applications users focus on using them instead. Blueprint creators and maintainers engrain their knowledge of installing and maintaining applications into their blueprints. 

For the benefit of blueprint authors and maintainers, Subutai provides workflows and tooling integrations to enable blueprint development using devops best practices and git for blueprint version control.

Applications for Everyone
-------------------------

One click cloud application installation is critical. People from all walks of life should be able to launch an application in their own p2p cloud instantly. It should be as easy as installing an iPhone application from the Apple App Store. Bridging this gap between non-technical users and open source products is crucial for the success of open source in the cloud era. Subutai Blueprints make cloud applications easy to install and use for mass consumption.

Authoring and Maintaining Blueprints
------------------------------------

While enabling users en mass, technically savvy, power users and blueprint maintainers are able to tap into the powerful features of the platform. These advanced features enable the construction of distributed, load balanced, and fault tolerant applications while using best practices to manage complexity.

### Continuous Provisioning Philosophy

Blueprints are generalized instructions on how to provision an application into a P2P cloud environment. They’re general in the sense they know nothing about the exact resources available to an environment and the network topology to make optimal choices. Blueprints just outline the steps needed to erect, update, or maintain an application when given infrastructure.

At application provisioning time, Subutai’s orchestration engine combines environment specific information with the blueprint’s general instructions to optimally allocate or purchase resources based on several factors called environment governance rules involving criteria such as:

- Resource Costs
- Performance Criteria
- Application Load Distribution
- Redundancy Requirements
- Security Requirements
- Peer and Operator Reputation

Provisioning occurs the first time an application is installed and subsequently to upgrade it, or to adjust resources and runtime parameters to changing conditions. The triggers to provision the application may be manual or automatic. Provisioning should be viewed as a perpetual process rather than a one time event. This is the only way to adapt to changing conditions to maintain a the "**desired state**". Automatic perpetual provisioning is enabled when an environment is flagged to use dynamic matching. The following screenshot show’s the governance rules used to manage dynamic environment and application provisioning on the Subutai Hub:

<span style="display:block;text-align:center">![Dynamic Match](images/dynamic_match.png)</span>


<!--
PARENT_PATH: /Guides
ORIGIN: github
-->
