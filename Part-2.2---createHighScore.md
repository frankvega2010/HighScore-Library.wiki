# HighScore-Library Wiki : Part 2.2 - createHighScore

Check the content of the library here!

### Introduction:

This function can be used to apply a default value to the already created HighScore Struct. This is useful to avoid getting unknown types of values in the HighScore.
**The default values are AAA for the Name and 0 for the Value.**

You can simply do this by typing `createHighScore(nameOfHighScore);` .

### Example Code:

`void createHighScore_Example()`

`{`

	`HighScore highscoretest;`


	`createHighScore(highscoretest);`


	`for (int i = 0; i < MAXSCORELENGHT; i++) // MAXSCORELENGHT is 32`

	`{`

		`cout << highscoretest.scoreList[i].name << " ";`

		`cout << highscoretest.scoreList[i].value << endl;`

	`}`

`}`

### Code Output:

![](https://i.imgur.com/hQt0giX.png)

### Next Parts:

Part 2.2 - [createHighScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.2---createHighScore)

Part 2.3 - [addScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.3---addScore)

Part 2.4 - [getScoreName & getScoreValue](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.4--getScoreName-&-getScoreValue)
