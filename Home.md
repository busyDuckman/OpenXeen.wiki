#Welcome to the OpenXeen wiki!

##Getting Started
To setup openXeen to play xeen:
* Checkout openXeen
* Copy your xeen files into same folder you put openXeen in.
* Start as per any other java application

This is a bit complicated for most, it will get better as openXeen develops.

##Code Layout

##General Notes
* The code is designed to allow for for graphics renderer plugins.  
  * Al rendering is performed by placing sprites into an ISceneComposition collection.
  * The renderer is then responsible for displaying those sprites.
  
* The code is designed to be generic around the concept of a Might and Magic Map.
   * Classes beginning with MaM (eg: MaMSprite) are generic to all "Might and Magic" Games.
   * Classes beginning with WoX (eg: WoXSprite) are specialised implementations for the "World of Xeen" (MaM IV to MaM V) engines.
  
* The code separates the concept of a _game_ from the concept of a _world+.
  * A Game is your characters, gold and items.
  * A world is the place you visit, or more precisely the version of MaM you are currently in.
     * NB: A world brings all your graphics...
