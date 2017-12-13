When creating wizards we need to ensure the accessibility of textboxes.

To link a label "label" with a textbox "text" you can use the following:
>Accessible accLabel = label.getAccessible();    
>Accessible accText = text.getAccessible();    
>accLabel.addRelation(ACC.RELATION_LABEL_FOR, accText);    
>accText.addRelation(ACC.RELATION_LABELLED_BY, accLabel);

This way a screenreader reads the corresponding label when hovering over a textbox.
