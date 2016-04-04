This is a short introduction how to use the Papyrus Textual Diagram Provider.

## Preparation
To follow this quick start, it is recommended to use the [Uml Examples](https://github.com/Cooperate-Project/PapyrusTextualDiagramProvider/tree/master/misc/de.cooperateproject.plantumlpp.examples) from this project. Start your Eclipse and import the example project into your Eclipse workspace.

## Transform Your First Diagram
First of all you have to open the "TextualDiagram View" and the "Model Explorer".
<a href="textualDiagramProviderImg/openViewMenu.png"><img src="textualDiagramProviderImg/openViewMenu.png" width="460" alt="Open TextualDiagram View"></a>  <a href="textualDiagramProviderImg/openView.png"><img src="textualDiagramProviderImg/openView.png" height="320" alt="Open TextualDiagram View"></a>


Now open the "IntroductionCourse" from the example project and select the use case diagram.
<a href="textualDiagramProviderImg/openUseCase.png"><img src="textualDiagramProviderImg/openUseCase.png" width="300" alt="Open UseCase"></a>


Switch now to the TextualDiagram View and you'll see that the selected use case diagram has been transformed into PlantUML notation.

<a href="textualDiagramProviderImg/translated.png"><img src="textualDiagramProviderImg/translated.png" width="600" alt="transformed"></a>


If you add or remove elements the TextualDiagram View will be updated. 

To stop the live transformation just click the stop button to the right and the live transformation will stop until you click it again.

<a href="textualDiagramProviderImg/stop.png"><img src="textualDiagramProviderImg/stop.png" width="350" alt="stop live transformation"></a>

You can use the resulting PlantUml code in any application that supports PlantUml for example the [PlantUML Web Server] (http://plantuml.com/plantuml/form) or you can enable graphical visualization for the PlantUML code by clicking the PlantUML viewer Button the right of the TextualDiagram View.

<a href="textualDiagramProviderImg/graphical_visualization.png"><img src="textualDiagramProviderImg/graphical_visualization.png" width="350" alt="open graphical visualization"></a>

Now the PlantUML Viewer will open and transform the PlantUml code into a UML diagram again.

<a href="textualDiagramProviderImg/plantumlViewer.png"><img src="textualDiagramProviderImg/plantumlViewer.png" width="600" alt="PlantUML viewer"></a>
