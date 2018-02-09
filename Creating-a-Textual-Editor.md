The goal of this page is to create a textual editor for a chosen diagram type that you can integrate in the Cooperate Modeling Environment. The required steps include
1. Definition and implementation of a [grammar](#definition-of-a-grammar) and a [meta model](#definition-of-a-meta-model)
2. [Implementation of state calculators](#implementation-of-state-calculators)
3. Implementation of automated issue resolutions
4. Implementation of outline
5. Implementation of comparator for CDO

## Foundations
* [Xtext](https://www.eclipse.org/Xtext/documentation/index.html)
  * Textual editor framework
  * Important topics: Grammar, quickfixes, validation, outline
* [EMF](http://www.vogella.com/tutorials/EclipseEMF/article.html)
  * Modeling framework for Eclipse
  * Important topics: Creating a meta model, generating code
* [UML 2.5](http://www.omg.org/spec/UML/2.5/PDF)
  * Official UML standard
  * Important topics depend on the chosen diagram type, you should read this on demand

## Definition of a meta model
The meta model defines the structure of the information displayed in your textual syntax. When working with Xtext, the structure of your meta model and your grammar are tigthly coupled. Therefore, it might be necessary to adjust the meta model and grammar together if you want to change anything.

First of all, you have to create a new plugin project:

* Create a plugin project that will include the meta model (it is best practice to name the project ...activity.metamodel if you create a meta model for an activity diagram)
  * Choose Eclilpse as the target platform in the wizard and do not change the default version
  * Create a new folder `model`
  * Add a dependency to `de.cooperateproject.modeling.textual.common.metamodel`

Afterwards, you can create the meta model in the `model` folder:
* Set the name, ns prefix and ns uri of the root package
* Load the textual commons resource
  * If the textual commons meta model is installed, use the registered packages and look for `http://www.cooperateproject.de/modeling/textual/commons`
  * If the textual commons meta model is located in your workspace, use the workspace browser and select the ecore model
* For every non-artificial parser rule in your grammar, create a concrete EClass
* For every feature in your grammar, create an according EStructuralFeature
* Use the base classes of the textual commons meta model whenever possible
  * Every concrete EClass that has a counterpart in the UML meta model has to (transitively) extend the UMLReferencingElement EClass
* Add interfaces, abstract classes, and relations to improve the structure of your meta model (e.g. to introduce reasonable inheritance structures)

Next, you have to create the generator model with the same name in the `model` folder:
* Create a new EMF generator model from the wizard
  * Give it the file name as the ecore model
  * Choose `Ecore model (CDO Native)`
  * Select your newly created ecore model
  * Select the root package of your ecore model as root package
  * Select all other referenced models in the bottom area of the dialog page
* Open the generator model
  * Select the root element
    * change the `Feature Delegation` in the group `Model` to `Dynamic`
    * change the `Model Directory` in the group `Model` from `.../src` to `.../src-gen`
  * Select the first entry under the root element
    * set the `Base Package` in the group `All` to the name of your plugin project
* Open the generator model in a text editor
  * For all entries in the `usedGenPackages` attribute, replace `../../` with `platform:/plugin/`

Finally, you should generate the code for model, edit, and editor plugins with the generator model. You have to regenerate the code everytime you change the model.

## Definition of a grammar
Before designing your grammar, please have a look at our [general syntax guidelines and existing syntaxes](http://www.uml4all.net/en/syntax.html). Additionally, you have to choose relevant elements for your diagram and omit elements that are not essential or that are rarely used.

First, you should create a new Xtext project.
* Select `Xtext Project From Existing Ecore Models` in the new wizard
* Select the generator model you created in the step before
* Choose your entry rule (usually you want to choose the XYDiagram element)
* Use the project name that you used for the meta model plugin but omit the `.metamodel`
* Use a short file extension (usually 3 digits) such as abbreviations suggested in the UML 2.5 standard Annex A
* Use the same name like the project name but append the diagram abbreviation
* Keep all settings regarding plugin generation as it is
* After pressing finish, 5 projects should have been created

In the next step, you can fix the errors in the generated grammar file:
* Delete all existing rules and start over
* Replace all import statements that are marked with the platform resource URI
  * old: `import "http://www.cooperateproject.de/modeling/textual/cls/Cls" `
  * new: `import "platform:/resource/de.cooperateproject.modeling.textual.cls.metamodel/model/cls.ecore"`

In order to generate code from your grammar file, you have to use the MWE2 workflow. Adjust the workflow in order to generate the code required for integration in the Cooperate Modeling Environment. You can use the template given below. Do not forget to replace every placeholder in angle brackets.
```
module <module qualifier, just keep it>

import org.eclipse.xtext.xtext.generator.*
import org.eclipse.xtext.xtext.generator.model.project.*
import de.cooperateproject.modeling.textual.xtext.generator.*

var rootPath = ".."
var basename = "<the base package you chose in the generator model when defining the meta model>"

Workflow {

    bean = org.eclipse.emf.mwe.utils.StandaloneSetup {
        platformUri = "${rootPath}"
        scanClassPath = true

        uriMap = {
            from = "platform:/plugin/org.eclipse.emf.codegen.ecore/model/GenModel.genmodel"
            to = "platform:/resource/org.eclipse.emf.codegen.ecore/model/GenModel.genmodel"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.emf.ecore/model/Ecore.genmodel"
            to = "platform:/resource/org.eclipse.emf.ecore/model/Ecore.genmodel"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.codegen.ecore/model/GenModel.genmodel"
            to = "platform:/resource/org.eclipse.uml2.codegen.ecore/model/GenModel.genmodel"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.uml/model/UML.genmodel"
            to = "platform:/resource/org.eclipse.uml2.uml/model/UML.genmodel"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.emf.codegen.ecore/model/GenModel.ecore"
            to = "platform:/resource/org.eclipse.emf.codegen.ecore/model/GenModel.ecore"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.emf.ecore/model/Ecore.ecore"
            to = "platform:/resource/org.eclipse.emf.ecore/model/Ecore.ecore"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.codegen.ecore/model/GenModel.ecore"
            to = "platform:/resource/org.eclipse.uml2.codegen.ecore/model/GenModel.ecore"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.uml/model/UML.ecore"
            to = "platform:/resource/org.eclipse.uml2.uml/model/UML.ecore"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.types/model/Types.genmodel"
            to = "platform:/resource/org.eclipse.uml2.types/model/Types.genmodel"
        }
        uriMap = {
            from = "platform:/plugin/org.eclipse.uml2.types/model/Types.ecore"
            to = "platform:/resource/org.eclipse.uml2.types/model/Types.ecore"
        }

        registerGeneratedEPackage = "org.eclipse.uml2.codegen.ecore.genmodel.GenModelPackage"
        registerGeneratedEPackage = "org.eclipse.emf.codegen.ecore.genmodel.GenModelPackage"
    }
    
    component = CooperateXtextGenerator {       
        configuration = {
            project = StandardProjectConfig {
                baseName = "${basename}"
                rootPath = rootPath
                runtimeTest = {
                    enabled = true
                    root = "../../tests/${basename}.tests"
                }
                eclipsePlugin = {
                    enabled = true
                }
                eclipsePluginTest = {
                    enabled = true
                    root = "../../tests/${basename}.ui.tests"
                }
                createEclipseMetaData = true
            }
            code = {
                encoding = "UTF-8"
                fileHeader = "/*\n * generated by Xtext \${version}\n */"
            }
            
        }
        
        language = StandardLanguage {
            name = "${basename}.<file extension starting with an upper case character, keep it>"
            fileExtensions = "<file extension, keep it>"
            
            referencedResource = "platform:/resource/${basename}.metamodel/model/<name of your genmodel file>.genmodel"
            referencedResource = "platform:/resource/${basename}.metamodel/model/<name of your meta model file>.ecore"
            referencedResource = "platform:/plugin/org.eclipse.uml2.uml/model/UML.ecore"
            referencedResource = "platform:/plugin/org.eclipse.uml2.uml/model/UML.genmodel"
            
            renameRefactoring = fragments.CooperateRenameGeneratorFragment2 auto-inject {}
            
            fragment = ecore2xtext.Ecore2XtextValueConverterServiceFragment2 auto-inject {}

            fragment = org.eclipse.xtext.generator.adapter.FragmentAdapter {
                fragment = org.eclipse.xtext.generator.formatting2.Formatter2Fragment {}
            }
            
            fragment = scoping.ImportNamespacesScopingFragment2 auto-inject {}
            fragment = exporting.QualifiedNamesFragment2 auto-inject {}

            quickFixProvider = fragments.CooperateQuickfixProviderFragment2 auto-inject {}

            generator = {
                generateStub = false
            }

            serializer = {
                generateStub = false
            }
            
            validator = fragments.CooperateValidatorFragment2 auto-inject {
                generateXtendStub = false
            }
                
            fragment = junit.Junit4Fragment2 {
                generateStub = false
                generateXtendStub = false
            }
                                
            fragment = fragments.CooperateCDOXtextFragment2 auto-inject {}
        }
    }
}
```

After editing the MWE2 workflow, you can execute it. This should lead to 4 additional projects. The workflow tries to adjust several files including the `plugin.xml` file every time you run the workflow. If the workflow is not able to merge the changes, there will be a `plugin.xml_gen` file. If this file exists, you have to merge the changes manually. Otherwise, the changes will not be applied.

After generating the plugins required for the textual editor, you have to adjust some parts of the generated code:
* \<basename\>.ui plugin - plugin.xml
  * Add the matching strategy `de.cooperateproject.modeling.textual.xtext.runtime.ui.editor.CooperateEditorMatchingStrategy` to the editor extension in the extension point `org.eclipse.ui.editors`
  * Add the category `de.cooperateproject.ui.preferences.cooperate` to the first page of the page extension in the extension point `org.eclipse.ui.preferencePages`
  * Add the term `Diagram` to the name of the first page of the page extension in the extension point `org.eclipse.ui.preferencePages`

Afer these changes, you can complete your grammar (and meta model). You can always test the editor after executing the MWE2 workflow, starting a new Eclipse instance, and creating an empty file ending with the file extension you specified.


## Implementation of State Calculators
In order to reduce the duplicated information between the textual and the graphical diagram, we aim for storing a piece of information only once. We can achieve this by leveraging the information stored in a central UML model that is shared between both diagram types.

The editor detects the UML model to be used via the file name of the textual diagram. In order to work properly, the default detection mechanism (see class `ConventionalUMLUriFinder`) requires the name of the textual diagram to match `model - textual.ext`, where `model` is the file name of the UML model without extension, `textual` is an arbitrary string (not containing - characters), and ext is the extension you configured above. A valid combination in case of the class diagram looks like this:
* `someUMLModel.uml`
* `someUMLModel - someTextualDiagramName.cls`

You can create the UML model by using the Papyrus diagram editor or manually. If you create the model manually, insert an element of type `Model` with the name `RootElement` as the root of the whole model. All other elements have to be nested below this root element.

A state calculator handles one concrete element type. If an element has more than one type (because of inheritance in the ecore model), the state calculators for every supertype of this element will be executed as well in arbitrary order. The order can, however, be influenced by the individual processors. They can define types that have to be processed before they can be executed. In a similar fashion, they can define types that shall not be executed anymore because they provide the same/modified functionality.

We will illustrate this with the following artificial example. Let's assume, there is a class `Class` that inherits from `Classifier`, which inherits from `UMLReferencingElement`. Additionally, `Class` inherits from `VisibilityHavingElement`. The state calculators of these classes define the following relationships:
* `Class` requires `UMLReferencingElement` to be processed earlier
* `VisibilityHavingElement` requires `Classifier` to be processed earlier
* `Class` replaces `Classifier`

![Inheritance hierarchy of model classes including dependencies and replacements](https://cooperate-project.github.io/hosting/wiki/img/stateCalculators_dependencies.svg)

The resulting order of processor execution will be
1. `UMLReferencingElement`
2. `Class`
3. `VisibilityHavingElement`
`Classifier` will not be executed anymore because it has been replaced by `Class`. The dependency from `VisibilityHavingElement` to `Classifier` has been redirected to `Class`.

![Resulting state calculator hierarchy](https://cooperate-project.github.io/hosting/wiki/img/stateCalculators_graph.svg)

The order of element processing can be adjusted as well. For instance, you can define that all classifiers are processed before the relations between these classifiers. This is useful if there are dependencies between elements. You can use the generated `DerivedStateElementComparator` in the `derivedstate` package of your Xtext project to achieve this. You simply have to define the given `compare` method. The elements will be processed in the order define by the comparator.

In order to reuse the information of the UML model, we have to perform three steps:
1. Mark the feature containing the information transient in the meta model
2. Provide state calculators that allow deriving the value of the feature from the UML model
3. Tell the textual editor that the feature shall still be shown in the text

In general, you should be able to derive all features from the UML model except the containment references. Have a look at the state calculators in the `de.cooperateproject.modeling.textual.common.derivedstate` package because they already handle many common tasks such as names.

### Meta Model Modification ###
The meta model modification is straight forward.
* Open the meta model using the ecore editor
* Find the attribute you want to be derived from the UML model
* In the properties view, set the value of `Transient` to `true`
* In the properties view, set the value of `Unsettable` to `true`
* Regenerate the model code after your change

### Creating State Calculators ###
All calculators have to implement the `IAtomicDerivedStateProcessor` interface. This interface has four methods, which perform the actual state calculation, return the processable type, define the requirements and replacements of the state calculator. It is beneficial to use the base class `AtomicDerivedStateProcessorBase` because it handles type-related issues automatically.

The sceleton of a state calculator looks like the following example:
```
@Applicability(applicabilities = DerivedStateProcessorApplicability.CALCULATION)
public class ImplementationCalculator extends AtomicDerivedStateProcessorBase<Implementation> {

    public ImplementationCalculator() {
        super(Implementation.class);
    }

    @Override
    protected void applyTyped(Implementation object) {
        ...
    }

    @Override
    public Collection<java.lang.Class<? extends EObject>> getReplacements() {
        return Arrays.asList(UMLReferencingElement.class);
    }

}
```
You have to set the type parameter of the base class `AtomicDerivedStateProcessorBase` to the concrete type you want to process. You have to pass the class of this type to the super constructor to allow automated type checking. The constructor of your state calculator must not contain any parameters. Afterwards, you implement the method `applyTyped`. You can specify replacements (as shown in the case above) and requirements by overriding the base class methods. You always pass the class object of the required/replaced type instead of the class of the processor. To specify the type of calculator, you have to place the annotation `@Applicability` before the class declaration. We will learn about the different types later.

Please note that you can use the Guice injection mechanism of Xtext in the calculators. You can use attribute or method injection but no constructor injection. This can be useful to gain access to the global scope or name calculators.

After implementing the calculator, you have to register it via the Eclipse extension point mechanism. Simply add a new extension to the extension point `de.cooperateproject.modeling.textual.xtext.runtime.derivedstate.processor` via the Manifest or Plugin editor of the containing plugin. Select the newly created calculator as the class of the extension.

In the following sections, you will learn about the concrete state calculator types.

#### State Initializers ####
State Initializers are called after opening the diagram. They initialize the values of the features based on the values of the UML model. You annotate them with the `INITIALIZATION` applicability. You can assume that the reference to the UML model element is set in this state because the diagram has been restored from the persisted version that requires these references to be set.

Please note that you must not initialize the features if it already contains a value. Therefore, you have to ensure that the value of the feature is not set by using `eIsSet()` or equivalent checks.

#### State Removers ####
State Removers are called before persisting and merging the diagram. They remove values of features that can be recalculated based on the UML model. You annotate them with the `CLEANING` applicability.

Please not that you must not remove the value of a feature if it does not match the value in the UML model. You have to ensure this by comparing the values via `equals` operations. If the values match, you have to remove the value by calling `eUnset`.

To handle removals of elements correctly in the textual editor, you have to handle `null` values in a special way. If the value of a feature is null and the method `undergoesAutomatedIssueResolution()` of the state calculator base class returns true, you have to set the feature again to null. This removes the unset flag from the feature and expresses that the value should be considered removed.

An example of the application of these rules is shown below for properties of a class diagram.

```
if (feature.flatMap(f -> referencedElement.map(e -> e.eGet(f, true)))
		.map(umlValue -> umlValue == object.getType()).orElse(false)) {
	object.unsetType();
} else if (object.getType() == null && undergoesAutomatedIssueResolution(object)) {
	object.setType(null);
}
```

#### State Calculators ####
State Calculators are called after every edit operation in the editor. They recalculate values of the features and adjust them if required by the changes.

In almost all cases, you want to specify a (transitive) dependency to `UMLReferencingElement` for state calculators because it calculates the reference to the corresponding UML element. Without this reference, you cannot reuse the information from the UML model element. You, however, have to replace `UMLReferencingElement` if your element cannot be uniquely identified by name. For instance, generalizations between classes usually do not have a name. Therefore, you have to implement your own reference calculation logic in that case.

The example below illustrates how the referenced element can be calculated without the UMLReferencingElement calculator, which is replaced by the Generalization calculator shown below.
```
@Override
protected void applyTyped(Generalization object) {
	if (object.getLeft() != null && object.getLeft().getReferencedElement() != null && object.getRight() != null
			&& object.getRight().getReferencedElement() != null) {
		org.eclipse.uml2.uml.Generalization umlGeneralization = object.getLeft().getReferencedElement()
				.getGeneralization(object.getRight().getReferencedElement());
		object.setReferencedElement(umlGeneralization);
		return;
	}
}
```

### Transient Value Service ###
By default, Xtext does not consider transient values when resolving feature values. This leads to errors after our meta model changes have been applied. To prevent this, we have to tell Xtext that it shall still consider our transient values.

There is a generated class that implements the `ITransientStatusProvider` interface in the `services` package of you Xtext project. You have to add the feature to the list `NON_TRANSIENT_FEATURES`. Use the package class of your meta model to find the matching EStructuralFeature. For instance, to refer to the abstract attribute of a class, you can use `ClsPackage.Literals.CLASS__ABSTRACT`.