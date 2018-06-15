The goal of this page is creating transformations between textual and graphical representations of a UML diagram. This requires the following steps:
1. Create projects
2. Create transformations
3. Create trace transformations

## Foundations
* QVT-O
   * Model to model transformation language
   * Important topics: General information about QVT-O language including incremental execution, language specifications only on demand
   * General introduction [[1]](http://help.eclipse.org/mars/topic/org.eclipse.m2m.qvt.oml.doc/references/M2M-QVTO.pdf) [[2]](http://primo.bibliothek.kit.edu/primo_library/libweb/action/display.do?doc=KITSRC318556863)
   * Language specifications [QVT 1.3](http://www.omg.org/spec/QVT/1.3/) [OCL](https://wiki.eclipse.org/Acceleo/OCL_Operations_Reference)
   * Incremental execution [informal description](https://www.eclipse.org/forums/index.php?t=getfile&id=26223)
* [EMF](http://www.vogella.com/tutorials/EclipseEMF/article.html)
  * Modeling framework for Eclipse
  * Important topics: Creating a meta model, generating code
* [UML 2.5](http://www.omg.org/spec/UML/2.5/PDF)
  * Official UML standard
  * Important topics depend on the chosen diagram type, you should read this on demand

## Create projects
We need one project hosting the transformations as well as helper code, and another one hosting the test cases.

* Create a project called `de.cooperateproject.modeling.transformation.XYZ` and replace XYZ by the name you used in your textual editor plugin name.
  * Add dependencies to
    * `org.eclipse.m2m.qvt.oml`
    * `de.cooperateproject.modeling.transformation.common`
    * your meta model plugin
    * `de.cooperateproject.modeling.transformation.registry`
  * Create a folder `transforms` in the project
  * Add the transforms folder to the binary includes in the build properties
  * Create an activator that exposes the plugin id of the project (see the [ClsActivator](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/bundles/de.cooperateproject.modeling.transformation.cls/src/de/cooperateproject/modeling/transformation/cls/ClsActivator.java) as an example)
  * Add an extension for the extension point 'de.cooperateproject.modeling.common.types' with the following characteristics
    * 'name' with an intuitive name for the diagram type (for the class diagram this is `Class`)
    * 'papyrusDiagramKind' with the `diagramKindId` from the `PapyrusDiagramStyle` element in the notation model (for the [class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/862bb695c942d040aff09079076bdbaeab9864ce/tests/de.cooperateproject.modeling.transformation.cls.tests/models/ClassDiagramSingleClass.notation) this is `org.eclipse.papyrus.uml.diagram.class`)
    * 'papyrusDiagramType' with the `type` attribute of the `Diagram` element in the notation model (for the [class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/862bb695c942d040aff09079076bdbaeab9864ce/tests/de.cooperateproject.modeling.transformation.cls.tests/models/ClassDiagramSingleClass.notation) this is `PapyrusUMLClassDiagram`)
    * 'textualFileExtension' with the file extension of your textual diagram files (for the class diagram this is `cls`)
  * Add an extension for the extension point `de.cooperateproject.modeling.transformation.registry.transformationfactories` with the following characteristics
  * `transformationfolder` with `foldername` `transforms`
  * `defaulttransformation` with
    * `diagramName` with the diagram name you have chosen above
    * `graphicalFileExtension` with `notation`
  * postprocessor
    * `direction` with `textual to graphical`
    * `class` with a newly created class `T2GPostProcessor` that looks like [the post processor for class diagrams](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/ef841b7374fee207dcee8045f261c4ba5f2bd484/bundles/de.cooperateproject.modeling.transformation.cls/src/de/cooperateproject/modeling/transformation/cls/postprocessors/T2GPostProcessor.java)

* Create a fragment bundle project called `de.cooperateproject.modeling.transformation.XYZ.tests` and replace XYZ by the name you used in your textual editor plugin name.
  * Set the host plugin to your transformation plugin
  * Add dependencies to
    * `de.cooperateproject.modeling.transformation.tests.common`
    * `org.junit`
    * `org.eclipse.emf.compare`
    * `com.google.guava`
  * Create an abstract class `XYZDirectionalTransformationTestBase` according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/ClsDirectionalTransformationTestBase.java)
  * Create an abstract class `XYZDirectionalTraceTransformationTestBase` according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/ClsDirectionalTraceTransformationTestBase.java)
  * Create a test class called `GraphicalToTextualXYZTest`according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/GraphicalToTextualClassTest.java). You can omit the methods marked with `@Test`.
  * Create a test class called `GraphicalToTextualXYZTraceTest`according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/GraphicalToTextualClassTraceTest.java). You can omit the methods marked with `@Test`.
  * Create a test class called `TextualToGraphicalXYZTest`according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/TextualToGraphicalClassTest.java). You can omit the methods marked with `@Test`.
  * Create a test class called `TextualToGraphicalXYZTraceTest`according to the example given for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/tests/de.cooperateproject.modeling.transformation.cls.tests/src/de/cooperateproject/modeling/transformation/cls/tests/TextualToGraphicalClassTraceTest.java). You can omit the methods marked with `@Test`.

## Create transformations
Our objective is to create a set of transformations that transform textual and graphical diagrams in a bidirectional and incremental way. Bidirectional means that the transformation can be executed in both directions. Incremental means that only a small set of changes is applied to an existing model that describes the required changes. The opposite would be a transformation that completely regenerates the target diagram. This, however, would remove all information that is not part of the transformation description, e.g. because there is no matching element that represents this information in the other diagram. We achieve this by coupling two unidirectional transformations and by transforming the trace record of the executed transformation into the trace record of the opposite transformation. For a detailed explanation of the approach, please refer to [our publication](http://ceur-ws.org/Vol-1827/paper5.pdf).

![Overview of coupled unidirectional transformations and trace transformations.](https://cooperate-project.github.io/hosting/wiki/img/bxTransformation_overview.svg)

In preparation for creating the transformations, please create the following two library files in the `transforms` folder
* `TransformationUtils_XYZ.qvto`
  * We will place string constants in this library later. For an example, please refer to the example for [the class diagram](https://github.com/Cooperate-Project/CooperateModelingEnvironment/blob/master/bundles/de.cooperateproject.modeling.transformation.cls/transforms/TransformationUtils_Class.qvto).
  * Add the following lines
```
library TransformationUtils_XYZ;

import TransformationUtils;
```
* `TraceUtils_XYZ.qvto`
  * This might contain queries and helpers required for the trace transformation later
  * Add the following lines
```
import TraceUtils;
import TransformationUtils_XYZ;

library TraceUtils_XYZ;
```

### General Approach for Creating Transformations
We cannot cover all ways of mapping diagrams because these mappings are often very specific for the covered diagram type. Instead, we give some general hints on creating mappings and finding necessary information.

We suggest working **element-wise** and test your transformation afterwards. This means that you start with mapping the root element, write the transformation for it, create a test case, and verify your transformation. Afterwards, you should choose a model element that is directly contained by an element that you already mapped. Even if we describe creating transformations and testing transformations separately, you should mix these two taks.

You must **not use transient features** in your transformation. You created transient features during the definition of the textual diagram and created state calculators to provide values for them during runtime. Our framework does, however, not guarantee that the state calculators have been executed before the transformation is executed. Therefore, you cannot rely on the values of these features. On the other side, you do not have to assign values to transient features because they will not be persisted anyway.

**Avoid incremental executing breaking statements** to ensure proper operation during runtime. Breaking operations are conditional blocks that are no inline conditionals, and element creation with the `object` operation. Incrementally breaks as well if you use unordered data structures (e.g. sets) in your statements. You can almost always avoid this by using an order preserving version. If your model yields a set as value of a feature, please consider setting the `ordered` attribute of the feature in the meta model to `true`. Additionally, do not define mappings with the same name because the incremental execution mode cannot distinguish them. Use the reset assignment operator `:=` instead of the addition operator `+=` if possible to avoid duplicated entries. For a complete list, please refer to [our publication](http://ceur-ws.org/Vol-1827/paper5.pdf) in Section 3.1.

Use **library features** whenever possible. You already include these libraries if you use the templates we provide in this tutorial. The contents of these libraries can be found by following the references in the editor or using [git](https://github.com/Cooperate-Project/CooperateModelingEnvironment/tree/master/bundles/de.cooperateproject.modeling.transformation.common/transforms). We provide common queries and mappings as well as string constants.

Create **trace transformations late** or at least after you are pretty sure that your regular transformations do not change too much anymore. Otherwise, you have to adjust the trace transformations with every change in the regular transformation, most probably.

### Create Text to Graphic Transformation
The transformation maps the textual diagram to its graphical counterpart. You have to create a transformation named `Textual_to_Graphical_for_XYZ.qvto` in the `transforms` folder. `XYZ` has to match the diagram name you defined in the extension point in the previous section.

The transformation starts with the following header:
```
import TransformationUtils_XYZ;

transformation Textual_to_Graphical_for_XYZ(in textual : TXT, inout graphical : NOTATION, in umlmodel : UML, in umlprimitives : UML);

modeltype NOTATION uses notation('http://www.eclipse.org/gmf/runtime/1.0.2/notation');
modeltype UML uses uml('http://www.eclipse.org/uml2/5.0.0/UML');
modeltype TXT uses xyz('http://www.cooperateproject.de/modeling/textual/xyz/XYZ');
modeltype ECORE uses ecore('http://www.eclipse.org/emf/2002/Ecore');
modeltype STYLE uses style('http://www.eclipse.org/papyrus/infra/gmfdiag/style');
modeltype TXTCMN uses textualCommons('http://www.cooperateproject.de/modeling/textual/commons');

main() {
    var diagrams := textual.rootObjects()[xyz::XYZDiagram];
    assert fatal (diagrams->size() = 1) with log ("Expected one diagram but got other number.", diagrams->size());
    diagrams->map diagramToDiagram();
}
```

