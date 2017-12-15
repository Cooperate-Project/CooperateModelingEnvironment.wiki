This page contains all required information in order to contribute to the Cooperate modeling environment.

## Setup
* Download [Eclipse Oxygen.1 Modeling Edition](https://www.eclipse.org/downloads/eclipse-packages/)
* Use the installation script from [the repository](https://github.com/Cooperate-Project/Cooperate/tree/master/releng/de.cooperateproject.modeling.dev) to install the required dependencies
 * File - Import - Install - Install Software Items from File
 * Select the installation script from [the repository](https://github.com/Cooperate-Project/Cooperate/tree/master/releng/de.cooperateproject.modeling.dev) that matches the Eclipse version
 * Continue and confirm the warning about unsigned packages
 * Restart Eclipse
* Setup a CDO server according to the description in [the repository](https://github.com/Cooperate-Project/CooperateModelRepository)
  * This is not necessary to build the bundles but might be neccessary for testing several features
* Checkout the whole repository and import all plugin projects

## Build / Deploy
* Deployment is done automatically by our build system
  * You will receive mails about failed builds if you set your email address correctly in git
* To test your changes before pushing, use maven
  * `mvn clean verify`