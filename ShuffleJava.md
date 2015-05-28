ShuffleJava is the runtime Java solution. It is what displays the GUI and allows the user to play through a card game. This page goes over the source code that makes up ShuffleJava. There are two Java packages, runtime and gui_2


##runtime Classes

Runtime contains the Java-based model backend. Its classes do most of the logical heavy lifting in the language. Most classes in this section are the Model to gui_2's View in standard MVC.

**Button**

The model for a clickable Button. It stores whether or not it has been clicked. GameState will reset its isClicked status every turn. 

**Card**

The model for a Card. A card has a final rank and suit in the form of both a string and an integer. Cards can also be compared to one another using the isSameAs(Card) function.  

**CardPile**

The model for any collection of Cards. Stores its Cards as an ArrayList. A CardPile knows if it is faceup/facedown, but _not_ if it is cascading/stacked/invisible, which is only relevant to the GUI (and therefore its View counterpart). 

**CardPileUtil**

Static util function class used to move Cards from one CardPile to another. 

**GameState**

The master Game class. The GameState owns the list of players and all card piles, and the list of ValidMoves. Created at the start of any game. 

**Player**

Model of a player in the game. Has a Player ID number, and a Boolean to tell whether or not the player is Human. Also owns a Score (currently not accessible in Shuffle language). 

**Printer**

Legacy/Debugging class that prints output to MPS console (NOT the in-GUI console.)

**ShuffleException**

The specialized Exception class for Shuffle-logic-related issues (e.g. throw a ShuffleException if the number of players is < 0.)

**ValidMove**

Represents a valid move in-game. Contains the name of the first pile, the second pile, and whether or not a move of cards has occurred. 

##gui_2 Classes
**ShuffleFrame**

A JFrame that contains GUI classes, the left one being the Console and the right one being the Canvas. ShuffleFrame also provides a function that allows printing to the Console. Window options (such as size) can be modified here.

**Console**

A JPanel which contains JTextPane within a JScrollPane. To add or change a text style, add a Style to the 'styles' array in the constructor.

**Canvas**

A class that is responsible for drawing the game grid and delegating drawing of cards, piles, and buttons. The Canvas class uses a map of locations for each UI component. The location proportion value in the map is a pair of numbers both ranging from 0 to 1. To get the absolute coordinates of any UI component, the location proportion numbers are multiplied with their respective canvas dimension.

All UI components are added to a list of components by using the function addShuffleComponent(). The Canvas can repaint itself and all components by calling its paint() function.





