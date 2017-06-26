# Customization of the Papyrus Editor
## Viewpoint Configuration
The Papyrus Viewpoint determines which graphical elements appear in the palette (usually on the right side of the editor) and which elements are proposed in the mouseover menus. We use the Viewpoint Configuration to show only the elements graphically, we can represent in our textual model. To provide our own Cooperate Viewpoint, we have to use the `org.eclipse.papyrus.infra.viewpoints.policy.custom` extension point. We registered the file `resource/CooperateModeling.configuration`. In this XML-file we specified rules describing what we want to see in the editor and to which diagram types we want this rules to apply. The file also defines a Stakeholder but currently we are not concerned with this. The file can be edited with the Papyrus Viewpoints Configuration Model Editor. 

The rules are listed under
_Papyrus Configuration > Cooperate Viewpoint > Cooperate Viewpoint :: UML Class Diagram_.
With 
`Palette: clazz.tool.* => deny` and `Assistant: * => deny`
we disabled all elements, so we just have to list the ones we want to show. 
For instance, to put the Comment back on the palette, we have to right click on _Cooperate Viewpoint :: UML Class Diagram_, then navigate to _New Child > Pallette Rule_, and then set the rules properties `Element = clazz.tool.comment` and `Permit = true`.

Generally the Viewpoint can be chosen by the users themself under _Papyrus > Viewpoints Configuration_. To set the Cooperate Viewpoint by default we use the `registerCooperateConfiguration()` method in the Activator of this plug-in.

For further reference take a look at the [Papyrus Guide](https://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.papyrus.infra.viewpoints.doc%2Ftarget%2Fgenerated-eclipse-help%2Fviewpoints.html&cp=66_1_0_3_1).

## Property View Context
The Property View shows and edits properties of the UML elements. The Papyrus Property View Context determines which properties are shown and how they are presented. We use our own Property View Context to show only properties, that can be represented in our textual model. To register our Context, we use the extension point `org.eclipse.papyrus.infra.properties.contexts`. We registered the XML-file `resource/CooperateProperties.ctx`, which also references the files in the `resource/ui` subdirectory. Users can also create their own Porperty View Context. In order to obtain an `.ctx` file to start of with, we originally cloned an existing context with the help of this mechanism. To do so, we have to open the View Menu of the Property View (the downwards arrow in the top right corner of the view) and click _Customize Properties view_. Then we select a Context that we want to modify, click _Copy to Workspace..._ and enter a name for this Context. The relevant files can be found under `<workspace>/.metadata/.plugins/org.eclipse.papyrus.views.properties/<name>`.

The file can be edited with the Papyrus Properties View Editor. The file defines Tabs and Views. Our Context contains only one Tab and several Views. Each View has Constraints, that decide whether the View applies to the selected element (and is shown) or not. Each View consist of Property Editors and Composites, that can be arranged in different Layouts. But as mentioned above, we only removed unnecessary Property Editors. 

See also the [Papyrus Guide](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.papyrus.views.properties.doc%2Ftarget%2Fgenerated-eclipse-help%2Fproperties-view.html&cp=65_1_1_0_5)