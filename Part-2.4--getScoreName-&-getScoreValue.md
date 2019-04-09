# HighScore-Library Wiki : Part 2.4 - Part 2.4  getScoreName & getScoreValue

Check the content of the library here!

### Introduction:
With this function you get the name of the player or/and the value of their score. This is useful if you ,for example, want to display this info to the screen.

You can do this by typing:

`getScoreName(highscoretest, index)` **index can be from 0 to 31.**

`getScoreValue(highscoretest, index)` **index can be from 0 to 31.**


### Example Code:

`void getScoreNameAndValue_Example()`

`{`

	`HighScore highscoretest;`


	`int index = 3;`


	`createHighScore(highscoretest);`


	`addScore(highscoretest, index, "Frank", 45);`


	`cout << getScoreName(highscoretest, index) << endl;`

	`cout << getScoreValue(highscoretest, index) << endl;`

`}`


### Code Output:

![](https://i.imgur.com/G5fqIWV.png)

### Next Parts:

Part 2.2 - [createHighScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.2---createHighScore)

Part 2.3 - [addScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.3---addScore)

Part 2.4 - [getScoreName & getScoreValue](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.4--getScoreName-&-getScoreValue)