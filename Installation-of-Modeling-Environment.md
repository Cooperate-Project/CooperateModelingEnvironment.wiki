The Cooperate Modeling Environment is available via our update sites:

| Type          | URL                                                      |
| ------------- | -------------------------------------------------------- |
| Releases      | https://cooperate-project.github.io/updatesite/release/  |
| Snapshots     | https://cooperate-project.github.io/updatesite/snapshot/ |

The release update site contains fairly stable builds intended for public testing or productive usage (later). The snapshot update site contains most recent builds and are likely less stable than the release versions.

In this manual, we assume that the Cooperate Model Repository is already installed and running. If this is not the case yet, please refer to the [installation instructions](https://github.com/Cooperate-Project/CooperateModelRepository/wiki/Installation) for the repository.

In order to install the Modeling Environment, please adhere to the following steps:
* Download and run Eclipse Neon SR1
  * You can use any Eclipse edition but the [Java Developer Edition](https://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/neon1a) is favorable
* Add the update site URL to your Eclipse installation (see [this external manual](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-127.htm) on how to add update sites to Eclipse)
* Install the Cooperate Eclipse extensions
  * Select the newly added update site
  * Select the all items of the category "Cooperate Modeling Environment"
  * Ensure you have ticked `Contact all update sites during install to find required software`
  * Use the `Next` button to review the extensions to be installed
  * Select `Agree` and use the `Next` button and accept the license
  * Wait for the installation to finish and accept the security warning about unsigned content
* Restart Eclipse in order to apply the changes

You installed all required extensions. Please see the [Quickstart Guide](Quick Start Guide of Modeling Environment) for more information on how to start using the modeling environment.