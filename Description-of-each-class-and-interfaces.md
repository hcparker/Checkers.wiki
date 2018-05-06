**Classes**

1. Board this class will only its cells and it can move pieces. It will not directly move piece, it will delegate this responsibility to cells
2. cell this class will be abstract till will point2D location variable, colour variable and Piece Interface. It will also have 2 abstract methods doyouhavepieceonyou() and MovePiece() method.
3. White cell this class will inherit cell class and it will contain list for pieces, ones that are on white cell
4. Black cell this class will implements piece interface. It will also have its colour and location fields and properties.
5. Red piece this class will implement piece interface. It will also have its colour and location fields and properties.

**Interface**
1. Piece this interface will have colour and location properties. It will be implemented by yellow and red pieces class