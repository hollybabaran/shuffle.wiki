ShuffleJava is the runtime Java solution. It is what displays the GUI and allows the user to play through a card game. This page goes over the source code that makes up ShuffleJava. There are two Java packages, runtime and gui_2


##runtime Classes

##gui_2 Classes
**ShuffleFrame**

A JFrame that contains GUI classes, the left one being the Console and the right one being the Canvas. ShuffleFrame also provides a function that allows printing to the Console. Window options (such as size) can be modified here.

**Console**

A JPanel which contains JTextPane within a JScrollPane. To add or change a text style, add a Style to the 'styles' array in the constructor.

**Canvas**

A class that is responsible for drawing the game grid and delegating drawing of cards, piles, and buttons. The Canvas class uses a map of locations for each UI component. The location proportion value in the map is a pair of numbers both ranging from 0 to 1. To get the absolute coordinates of any UI component, the location proportion numbers are multiplied with their respective canvas dimension.

All UI components are added to a list of components by using the function addShuffleComponent(). The Canvas can repaint itself and all components by calling its paint() function.





