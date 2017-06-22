# Customization of the Papyrus Editor
## Viewpoint Configuration
The Papyrus Viewpoint determines which graphical elements appear in the palette (on the right side of the editor) and which elements are proposed in the mousehover menus. To provide our own Cooperate Viewpoint, we have to use the `org.eclipse.papyrus.infra.viewpoints.policy.custom` extension point. We registered the file `resource/CooperateModeling.configuration`. In this XML-file we specified rules describing what we want to see in the editor and to which diagram types we want this rules to apply. The file also defines a Stakeholder but currently we are not concerned with this. The file can be edited with the Papyrus Viewpoints Configuration Model Editor. 

The rules are listed under
_Papyrus Configuration > Cooperate Viewpoint > Cooperate Viewpoint :: UML Class Diagram_.
With 
`Palette: clazz.tool.* => deny` and `Assistant: * => deny`
we disabled all elements, so we just have to list the ones we want to show. 
For instance, to put the Comment back on the palette, we have to right click on _Cooperate Viewpoint :: UML Class Diagram_, then navigate to _New Child > Pallette Rule_, and then set the rules properties `Element = clazz.tool.comment` and `Permit = true`.

Generally the Viewpoint can be chosen by the users themself under _Papyrus > Viewpoints Configuration_. To set the Cooperate Viewpoint by default we use the `registerCooperateConfiguration()` method in the Activator of this plug-in.

For further reference take a look at the [Papyrus Guide](https://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.papyrus.infra.viewpoints.doc%2Ftarget%2Fgenerated-eclipse-help%2Fviewpoints.html&cp=66_1_0_3_1).