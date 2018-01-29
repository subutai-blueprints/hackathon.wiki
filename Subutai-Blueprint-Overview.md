Several application installation mechanisms exist for Subutai including Blueprints. Blueprints install, update, and keep applications operating optimally in P2P Environments.

Blueprints encapsulate users from the details of application installation and maintenance. Instead of wasting time and energy on figuring out how to install and maintain applications users focus on using them instead. Blueprint creators and maintainers engrain their knowledge of installing and maintaining applications into their blueprints. 

For the benefit of blueprint authors and maintainers, Subutai provides workflows and tooling integrations to enable blueprint development using devops best practices and git for blueprint version control.

Applications for Everyone
-------------------------

One click cloud application installation is critical. People from all walks of life should be able to launch an application in their own p2p cloud instantly. It should be as easy as installing an iPhone application from the Apple App Store. Bridging this gap between non-technical users and open source products is crucial for the success of open source in the cloud era. Subutai Blueprints make cloud applications easy to install and use for mass consumption.

Authoring Blueprints
--------------------

While enabling users en mass, technically savvy, power users and blueprint maintainers are able to tap into the powerful features of the platform. These advanced features enable the construction of distributed, load balanced, and fault tolerant applications while using best practices to manage complexity.

### Continuous Provisioning

Blueprints are generalized instructions on how to provision an application into a P2P cloud environment. They’re general in the sense they know nothing about the exact resources available to an environment and the network topology to make optimal choices. Blueprints just outline the steps needed to erect, update, or maintain an application when given infrastructure.

At application provisioning time, Subutai’s orchestration engine combines environment specific information with the blueprint’s general instructions to optimally allocate or purchase resources based on several factors called environment governance rules involving criteria such as:

<p>
<img align="right" height="450" src="https://github.com/subutai-blueprints/hackathon/wiki/images/dynamic_match.png">
</img>
</p>

- Resource Costs
- Performance Criteria
- Application Load Distribution
- Redundancy Requirements
- Security Requirements
- Peer and Operator Reputation

Provisioning occurs the first time an application is installed and subsequently to upgrade it, or to adjust resources and runtime parameters to changing conditions. The triggers to provision the application may be manual or automatic. Provisioning should be viewed as a perpetual process rather than a one time event. This is the only way to adapt to changing conditions to maintain a the "**desired state**". Automatic perpetual provisioning is enabled when an environment is flagged to use dynamic matching. The screenshot show’s the governance rules used to manage dynamic environment and application provisioning on the [Subutai Hub](https://hub.subut.ai).

These rules are used to match peers dynamically to the needs of the environment owner and to respond to changes over time. Some of these same parameters are also available to Blueprint authors. Blueprints use them to produce an initial set of peers an environment owner can choose from when creating a new environment using a blueprint. Later on the environment owner can use similar settings to enable dynamic peer matching for their environments.

### Blueprint Composition

Blueprints were designed to be version controlled from the start since they essentially represent [Infrastructure as Code](http://searchitoperations.techtarget.com/definition/Infrastructure-as-Code-IAC). So technically, a blueprint can have anything in it that you can put into a git repository. 

All blueprints **MUST** have a specification file named "__Subutai.json__" in the root of the git repository. This file specifies various parameters that govern how the blueprint is used by the Subutai P2P Platform. The JSON file is pretty simple, take a look ...

### A Simple Blueprint

Let's dive right in and take a look at a very simple blueprint to get a quick sense of what they look like. This minimal blueprint specifies the most simple application. It installs a web server for a static website with a single container. The blueprint can be used to create a new environment, or add the application (not much of one with its container) to an existing environment:

```json
{
  "name": "My-Website",
  "description": "My static website",
  "containers": [ {
      "hostname": "www",
      "template": "apache",
      "peer-criteria": "HTTP-GROUP",
      "size": "SMALL",
      "port-mapping": [
        {
          "protocol": "http",
          "domain": "mywebsite.env.subutai.cloud",
          "internal-port": "80",
          "external-port": "80"
        },
        {
          "protocol": "tcp",
          "domain": "mywebsite.env.subutai.cloud",
          "internal-port": "22",
          "external-port": "4040"
        }
      ]
    }
  ],
  "peer-criteria": [ 
    {
      "name": "HTTP-GROUP",
      "max-price": "5",
      "avg-cpu-load": "50",
      "min-free-ram": "128",
      "min-free-disk-space": "10"
    }
  ]
}
```

The top level JSON object holds attributes for the '_name_' of the environment to be created, and a '_description_' of the new environment. Incidentally, these fields are ignored when adding the application to an existing environment.

Things start getting interesting in the '_containers_' array of JSON objects. These are references to container templates to use to build container hosts within the P2P environment. The attributes are listed with a brief description in the table below:

| Attribute      | Value Type | Description                                                      |
| -------------- | ---------- | ---------------------------------------------------------------- | 
| hostname       | String     | the name of the container host in the environment                |
| template       | String     | the template to use from the template repository                 |
| peer-criteria  | String     | reference to the peer selection criteria section                 |
| size           | Enum       | [the container size: TINY, MEDIUM, SMALL, LARGE, HUGE](https://github.com/subutai-blueprints/hackathon/wiki/What-is-%22Goodwill%22%3F#container-sizes)|

The '_port-mapping_' attribute is a an array of port and DNS name mapping settings. Here we're mapping service ports to be exposed by the container: both HTTP and SSH are exposed to the outside world. **NOTE**: all Subutai Containers templates are required to have at least SSH installed and available even if not exposed outside of a [Subutai Environment]().

Everything pretty much makes sense except perhaps this peer-criteria reference. It is a pointer into the next JSON object array of peer selection criteria. As mentioned earlier, these are similar to query parameters used to lookup peers satisfying some constraints. The criteria is used to offer the users of the blueprint an initial list of peers to select from which satisfy the blueprint author's suggested environmental conditions:

| Attribute      | Value Type | Description                                                      |
| -------------- | ---------- | ---------------------------------------------------------------- | 
| name           | String     | the name of the peer-criteria to reference it                    |
| max-price      | Integer    | the maximum price to pay for a container in "Goodwill" per hour  |
| avg-cpu-load   | Integer    | the maximum cpu load on the peer as a percentage                 |
| min-free-ram   | Integer    | the minimum RAM (in MB) that **MUST** be available on the peer   |
| min-free-disk-space | Integer | the minimum free disk (in GB) that **MUST** be available on the peer |

Using these and other parameters blueprint authors specify some basic environmental recommendations for the application's infrastructure stack to operate properly. The container infrastructure is then installed on the peers selected by blueprint users.

<p>
<img align="right" height="400" src="https://github.com/subutai-blueprints/hackathon/wiki/images/github_projects.png">
</img>
</p>

### Using the Blueprint

Go ahead and fork this blueprint from [example-website](https://github.com/subutai-blueprints/example-website). Then log into your account on the [Subutai Hub](https://hub.subut.ai). We can launch the blueprint by adding the GitHub Repository you just forked to your account. 

To add the repository, right click on your account with mini avatar in the upper right hand corner. You'll see a popup menu drop down to manage various settings. You'll see a '_GitHub Projects_' menu item as seen on the image to the right. Select it to goto the GitHub area where you can authorize your GitHub account. In the upper left hand corner you'll see the following '_Authorize_' button. 

![GitHub Authorize](images/github_authorize.png)

Press it to authorize you GitHub account. You should then see all with a Subutai.json file at the root will be loaded. Here's what my account looks like after loading the repository:

![GitHub Authorize](images/github_loaded.png)

From here, an environment can be built with the blueprint or used to install it into an existing environment with the '_Build_' button. The blueprint can be displayed using the '_View_' button. If changes are made to the git repository the blueprint can be reloaded. When building a reload is automatically performed to make sure the freshest blueprint in the repository branch is used.

### Using Variables

This is a boring and static blueprint without much flexibility. It is not very feasible is it? 

- What if you want users to pick their own domains?
- What about setting the environment name?
- Can users pick their own ports to expose their application services?

These are all very valid questions and can be addressed through the use of variables. Blueprint authors can define variables to parameterize all aspects of the application. 

### Ansible Playbooks

<!--
PARENT_PATH: /Guides
ORIGIN: github
-->
