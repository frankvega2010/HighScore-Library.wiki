# HighScore-Library Wiki : Part 2.3 - addScore

Check the content of the library here!

### Introduction:

This function is used to add a new Score to the already created HighScore struct. By typing the name of the HighScore,the index of the array, the name of the player and a value for the score you can properly add it to the list!

`addScore(highscoretest, index, "Frank", 45);`
**index can be any number from 0 to 31**

### Example Code:

`void addScore_Example()`

`{`

	`HighScore highscoretest;`


	`int index = 3;`


	`createHighScore(highscoretest);`


	`addScore(highscoretest, index, "Frank", 45);`


	`cout << highscoretest.scoreList[index].name << " ";`

	`cout << highscoretest.scoreList[index].value << endl;`

	`cout << endl;`


	`for (int i = 0; i < MAXSCORELENGHT; i++) // MAXSCORELENGHT is 32`

	`{`

		`cout << highscoretest.scoreList[i].name << " ";`

		`cout << highscoretest.scoreList[i].value << endl;`

	`}`

`}`


### Code Output:

![](https://i.imgur.com/IjY4buk.png)

### Next Parts:

Part 2.2 - [createHighScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.2---createHighScore)

Part 2.3 - [addScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.3---addScore)

Part 2.4 - [getScoreName & getScoreValue](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.4--getScoreName-&-getScoreValue)