Candidates
----------

-   [ModelBus](https://www.modelbus.org/en/modelbusoverview.html)

-   [CDO](https://wiki.eclipse.org/CDO)

Requirements
------------

| ID | Name | Category | Description | Reason | Critical | Related |
|:---|:-----|:---------|:------------|:-------|:---------|:--------|
|1 | EMF-based XMI supported | Functional | The repository shall be model-oriented and able to detect and version changes in EMF-based models that are seraliazed in XMI | EMF-based XMI serializations of models are commonly used in Eclipse | high | |
|2 | Team Provider Interface | Functional | The team provider interface is the integration mechanism of a repository in Eclipse. The repository shall be integrated seamlessly in Eclipse, which makes it usable for custom implementations as well. | Seamless integration into Eclipse, common approach for using it during development | medium | |
|3 | Versioning | Functional | Versioning tracks all versions of committed files | Reverting is resolution strategy for conflicts | high | |
|4 | Interactive Modeling | Functional | Interactive Modeling becomes possible by a notification mechanism for fine-grained changes. Often, an adapter for a popular editor is available. | Reduces implementation effort for collaborative editor | medium | 11,12|
|5 | Logging | Maintenance | The log files are relevant for tracking down issues. The logging should contain relevant information. The verbosity should be selectable. | Log files allow tracking down issues | high | 6|
|6 | Actively Supported | Maintenance | The vendors shall still actively maintain the tool. This includes answering questions and fixing bugs. | Found issues are resolved by developers | medium | 5|
|7 | Source Code Available | Maintenance | The source code shall be available in a public repository or on request | Found issues can be fixed by ourselves | medium | 8|
|8 | Open Source License | Legal | The open source license shall include the rights to adjust the software and ship the changed software. | The open source license allows adjusting the source code to our needs if necessary | medium | 7|
|9 | Usable for free | Legal | Solution shall be usable for free in private and professional environments | Our core solution shall be available freely | high | |
|10 | Customizable Workflow | Functional | The repository has an internal workflow when changes arrive. This workflow should be customizable to include custom transformations before or after storing the changes in the repository. | Integration transformations into the repository reduces effort of client or dedicated server | low | |
|11 | Integration Graphical Editor | Functional | A graphical editor can make use of the repository. This includes commits, conflict resolution, and interactive editing if available. | Saved effort for integrating the graphical editor if we choose this one | optional | 4|
|12 | Integration EA | Functional | There is an extension for Enterprise Architect that allows importing/exporting models from/to the repository. Ideally, interactive modeling is also available. | Saved effort for integrating Enterprise Architect | optional | 4|

Evaluation Results
------------------

Choice
------
