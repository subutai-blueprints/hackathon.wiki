Several application installation mechanisms exist for Subutai including Blueprints. Blueprints install, update, and keep applications operating optimally in P2P Environments.

Blueprints encapsulate users from the details of application installation and maintenance. Instead of wasting time and energy on figuring out how to install and maintain applications users focus on using them instead. Blueprint creators and maintainers engrain their knowledge of installing and maintaining applications into their blueprints. 

For the benefit of blueprint authors and maintainers, Subutai provides workflows and tooling integrations to enable blueprint development using devops best practices and git for blueprint version control.

Applications for Everyone
-------------------------

One click cloud application installation is critical. People from all walks of life should be able to launch an application in their own p2p cloud instantly. It should be as easy as installing an iPhone application from the Apple App Store. Bridging this gap between non-technical users and open source products is crucial for the success of open source in the cloud era. Subutai Blueprints make cloud applications easy to install and use for mass consumption.

Authoring and Maintaining Blueprints
------------------------------------

While enabling users en mass, technically savvy, power users and blueprint maintainers are able to tap into the powerful features of the platform. These advanced features enable the construction of distributed, load balanced, and fault tolerant applications while using best practices to manage complexity.

### Continuous Provisioning

Blueprints are generalized instructions on how to provision an application into a P2P cloud environment. They’re general in the sense they know nothing about the exact resources available to an environment and the network topology to make optimal choices. Blueprints just outline the steps needed to erect, update, or maintain an application when given infrastructure.

At application provisioning time, Subutai’s orchestration engine combines environment specific information with the blueprint’s general instructions to optimally allocate or purchase resources based on several factors called environment governance rules involving criteria such as:

- Resource Costs
- Performance Criteria
- Application Load Distribution
- Redundancy Requirements
- Security Requirements
- Peer and Operator Reputation

Provisioning occurs the first time an application is installed and subsequently to upgrade it, or to adjust resources and runtime parameters to changing conditions. The triggers to provision the application may be manual or automatic. Provisioning should be viewed as a perpetual process rather than a one time event. This is the only way to adapt to changing conditions to maintain a the "**desired state**". Automatic perpetual provisioning is enabled when an environment is flagged to use dynamic matching. The following screenshot show’s the governance rules used to manage dynamic environment and application provisioning on the [Subutai Hub](https://hub.subut.ai):

<span style="display:block;text-align:center">![Dynamic Match](images/dynamic_match.png)</span>

These rules are used to match peers dynamically to the needs of the environment owner and to respond to changes over time. Some of these same parameters are also available to Blueprint authors. Blueprints use them to produce an initial set of peers an environment owner can choose from when creating a new environment using a blueprint. Later on the environment owner can use similar settings to enable dynamic peer matching for their environments.

### Blueprint Composition

Blueprints were designed to be version controlled from the start since they essentially represent [Infrastructure as Code](http://searchitoperations.techtarget.com/definition/Infrastructure-as-Code-IAC). So technically, a blueprint can have anything in it that you can put into a git repository. 

All blueprints **MUST** have a specification file named "__Subutai.json__" in the root of the git repository. This file specifies various parameters that govern how the blueprint is used by the Subutai P2P Platform. The JSON file is pretty simple.

### Example Simple Blueprint

Let's dive right in and take a look at a very simple blueprint to get a quick sense of what they look like. This minimal blueprint simply creates an environment with a single container application. It can also be used to add that application to an existing environment.  

```json
{
  "name": "My-Website",
  "description": "My static website",
  "containers": [ {
      "hostname": "web-server",
      "template": "apache",
      "peer-criteria": "HTTP-GROUP",
      "size": "MEDIUM"
    }
  ],
  "peer-criteria": [ 
    {
      "name": "HTTP-GROUP",
      "max-price": "5",
      "resource-availability": {
	    "avg-cpu-load": "50",
	    "min-free-ram": "128",
	    "min-free-disk-space": "10"
	}
    }
  ]
}
```

The top level JSON object holds attributes for the '_name_' of the environment to be created, and a '_description_' of the new environment. Incidentally, these fields are ignored when adding the application to an existing environment. Pretty boring!

Things start getting interesting in the '_containers_' array of JSON objects. These are references to container templates to use to build container hosts within the P2P environment. The attributes are listed with a brief description in the table below:

| Attribute      | Value Type | Description                                                      |
| -------------- | ---------- | ---------------------------------------------------------------- | 
| hostname       | String     | the name of the container host in the environment                |
| template       | String     | the template to use from the template repository                 |
| peer-criteria  | String     | reference to the peer selection criteria section                 |
| size           | Enum       | [the container size: TINY, MEDIUM, SMALL, LARGE, HUGE](https://github.com/subutai-blueprints/hackathon/wiki/What-is-%22Goodwill%22%3F#container-sizes)|


<!--
PARENT_PATH: /Guides
ORIGIN: github
-->
