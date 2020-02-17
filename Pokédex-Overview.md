# Pokédex Overview
### This is a course project for CSE 154 at University of Washington.
### This project uses AJAX to fetch data from API provided by UW CSE Department:
   * https://courses.cs.washington.edu/courses/cse154/webservices/pokedex/pokedex.php  
   * https://courses.cs.washington.edu/courses/cse154/webservices/pokedex/game.php  
#### [API Document](https://courses.cs.washington.edu/courses/cse154/webservices/pokedex/docs/)


***
**This Pokédex web page will fetch data from API provided by UW CSE Department to display images in the Pokédex. Everytime an user select a known Pokémon from the Pokédex, the given Pokémon's information will be requested from API in JSON format and will be displayed on the Pokémon card** 
***
**The initial Page will show a Pokémons card with its name, health point, type icon, weakness icon, description and available moves on the left. A Pokédex container will be displayed on the right. The Pokédex will show the picture of the Pokémons the users own. Unknown Pokémons' pictures will be displayed in shadow until user capture them.**  

**Example of Initial Page:**  

![Initial Page](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Initial-Page.png)

***
**After users select the Pokémon they want, they can click the 'Choose This Pokémon' to go to battle with another random Pokémon. Each If users' Pokémon wins the battle, then the other Pokémon is captured and will be shown in Pokédex.**  
 
**Example of Battle View:**  
 
![Battle View 1](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Battle-View.png)  
  
![Battle View 2](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Battle-View2.png)

***
**There are three outcomes of the battle: _Win, Lose and Flee_**  

**Example of Winning Battle:**  
 
![Battle Won](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Battle-Won.png)

***
**Example of Losing Battle:**   

![Battle Lost](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Battle-Lost.png)

***
**Example of Fled Battle:**  
 
![Battle Flee](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Bettle-Flee.png)

***
**Example of Main Page after Several Battles:**  
 
![Main Page With Pokemon Collection](https://github.com/WayneWang86/Pokedex-Basic-Features/blob/master/images/Main-Page-With-Pokemons.png)
