# HighScore-Library Wiki : Part 2. Usage

Check the content of the library here!

### Introduction:

This library comes with 2 simple structs, which are:

`struct Score`

`{`

	`string name;` // Name of the player
	`int value;` // Value of the score

`};`

`struct HighScore`

`{`

	`Score scoreList[MAXSCORELENGHT];` // An array of scores, which includes a name and a value.

`};`

**As you can see, _MAXSCORELENGHT_ is a fixed value of 32. You cannot include more than 32 different scores in one HighScore.**


It also comes with 4 basic but useful functions, these are:

* void createHighScore(HighScore& score);
* void addScore(HighScore& score, int index, string name, int value);
* string getScoreName(HighScore& score, int index);
* int getScoreValue(HighScore& score, int index);

We will look at each one of these functions in the next pages:

Part 2.2 - [createHighScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.2---createHighScore)

Part 2.3 - [addScore](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.3---addScore)

Part 2.4 - [getScoreName & getScoreValue](https://github.com/frankvega2010/HighScore-Library/wiki/Part-2.4--getScoreName-&-getScoreValue)

See you next time!