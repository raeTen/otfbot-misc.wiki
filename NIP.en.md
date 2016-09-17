#[[https://github.com/raeTen/otfbot-misc/blob/master/images/nip1.png|alt=NIP]]

##NoHead is perfect. Conventional IRC-Quizzing could be branded relic.

The IRC-Game **NIP** represents an innovative quiz program extraordinaire. 
In contrast to conventional quiz programs the goal is not to answer a given **NIP-Question** by disposed general knowledge.
The goal is rather to create "wrong" (own) answers for a given **NIP-Question** instead, which just *looks like* a correct answer
for the given **NIP-Question** to the other mates. The piviot is letting your given answer shiny enough to take the other mates in. You'll get 3 points 
for each mate who decided your answer is the correct one.
"Wrong" doesn't mean those self-compiled answers have to be or should be really wrong, but they could be totally wrong as well. 
In many situation a given "wrong" answer could entirely be correct in sense of the question, e.g. the answer is synonymous to the "correct" answer.
In relation to "wrong" answers, there are no limits, it's up to you to be creative.
Choosing the correct origin answer is being rewarded with a single point.

It arises NIP-Questions should be special in a way which is hard to explain, there are some clues about how they could be designed.
It's a point to find out how-to create NIP-Question at all, any clue about is desired as well. The only binding rule is having a valid
answer to the NIP-Question.
They should be difficult and hard to be answered. Finally it's meaningless and no real advantage to use aids e.g. Internet to answer the question.


_You won't need more information about this game, you'll pickup everything by spectating for a short time_

[NIP via iz-smart webchat (browser)](https://webirc2.iz-smart.net/?encoding=utf&nick=Nippie?#nip)

[NIP via mibbit webchat (browser)](http://widget01.mibbit.com/?server=irc.iz-smart.net&channel=%23nip&noServerNotices=true&noServerMotd=true&forcePrompt=true)

[IRC NIP channel](irc://irc.iz-smart.net/#nip)

If you like to know more beforehand, just read on:

###===== Fundamentals =====
Anyone could start the game by !startgame and will become the **Game-Admin**, who has some more control on game functionalities.
After all mates have joined the game, the bot will announce the **Quiz-Master** "randomly" but in turn. 
The Quiz-Master turns into spectating the lap after he has completed his sole task to generate the **NIP-Question** and the origin answer.
Ideally every mate is ready with some NIP-questions at all.
It also could be arranged that the bot could help out with generating a **NIP-Question** and origin answer by using an optional NIP-Database.
It's then the Game-Masters decision to use the database by **`!nipme`** though he/she won't get a favour point for sending in
an own self-made NIP-Question/Answer. The **Game-Admin** could set this reward to [0-5] points by using **`!nipvalue`** right before the game starts the first lap.

You won't need to know everything about the game, the bot conducts the game by verbosity.
As stated above, you'll pick up everything you have to know to be in by spectating two or three laps.

###===== Clues about NIP-question =====
There is no nostrum on how to create these question. It's no fault if one comes up with apparently incapable **NIP-question**. They could
produce fun as well. And the latter represents the main argument for any game, doesn't it?

A **NIP-Question** is …
  * … not or hard to be answered 
  * … exotic and not purly a question of general knowledge
  * … fired up in a way a fast investigation is not possible
  * … e.g. relevant to a hyper-linked picture 
  * … a riddle or an opened-end issue
  * … associational but comprehensible
  * … you are welcome to complete this list

As mentioned above it is a good idea to have a few *NIP-Questions" ready right before joining a game.
A good resource for conceptions is to use wikipedias random articles [[https://en.wikipedia.org/wiki/Special:Random]]


###==== Rating ====
  * The choice of the origin answer gives a score of 1
  * The choice of a wrong custom answer gives a score of 0
  * Three points per selected custom "wrong" answer for its author 
  * A bonus of 2 points for the author is fired up if his custom "wrong" answer has been selected more than 2 times. 
  * Self-generating the **NIP-Question** is giving a score of 1, using !nipme does not.

###__Some hints on Scoring__

* The scoring has been tested explicitly. Some situations could emerge confusion, e.g. the **Quiz-Master** votes an answer, and the author of this answer gets enraged about not being scored for. Well, the **Quiz-master** is not in game for the time he is **Quiz-Master**, so (s)he could fire up a selection, but this is not going to be evaluated by the bot. That goes ditto for mates which are not in the (!)players list.

* Situations with equal answers are confusion-susceptible, too. After game lap, the bot resolves who gave which answer, so the scoring is reproducible.

* There will be no rewards for mates with no given custom answer. There will be a hint during run of play.

###==== NIP commands overview ====

* **`ich|huhu|me`**     `Only at the beginning, the avowal to be in game`
* **`!startgame`**    `First use starts the phase for collecting mates, second time it starts the game, hereinafter only`
* **`!restartgame`**  `will be recognised which starts the next laps. In that way, the game could be paused.`
* **`!autorestart`**  `The **Game-Admin** could decide to let the bot "!restartgame" automatically`
* **`!abortgame`**    `The **Game-Admin** could end up the game, better all use !vote end, if no timelimit or laplimit has been set. If a limit has been set, it takes place what hits first. (time/laplimit vote end or abortgame)`
* **`!vote end`**     `Well, self-explaining`
* **`!timelimit`**    `Shows if a timelimit has been set. The **Game-Admin** could set it by appending a time in minutes`
* **`!laplimit`**     `Shows if a laplimit has been set. The **Game-Admin** could set it by appending an integer`
* **`!joingame`**     `Mate joins a game`
* **`!partgame`**     `Mate exits from game. Earned points will be saved (to hall of fame,too). Joining again to continue is possible as well while the game is running.`
* **`!vote ende`**    `All the same if timelimit/laplimit is being set, this could be used to end a game before.`
* **`!status`**       `Shows the state of game and necessary activities`
* **`!players`**      `Shows who is in and how, Game-master is coloured red, Game-admin is underlined.`
* **`!hof [n page]`** `Shows the ranking within hall of fame`
* **`!halloffame`**   `Same as above`
* **`!place`**        `Shows your ranking within hall-of-fame [or any given nickname]`
* **`!favorits`**     `Shows statistics about how many "3"-points one got from who`
* **`!groupies`**    `=!favorits`
* **`!scores`**       `Gives the actual distribution of points (running or lastly finished game)`
* **`!niphelp`**      `Well, some hints`
* **`!rules`**        `Where to find THIS `
* **`!resetgame`**    `Could be used by Game-Master in case of whishing to edit the **NIP_Question** (and answer)`
* **`!kill`**         `Game-Admin gets rid of himself, he could be still in game, after game settings (!autorestart) were made. Or any other mate could overtake Game-Admin status by (!)re(startgame)`

* **`!autoremove`**   `The **Game-Admin** could en/disabled autoremoving, which pictures removing mates with no signs of life.`
* **`!splitpoints`**  `Default the bots resolves distribution of points in detail, the **Game-Admin** could disable it.`
* **`!gamespeed`**    `Toggles between normal and fast. With "fast" forced response times are halved.`
* **`!nipvalue [0-5]`**    `The Game-Admin could define another worth-value for sending in the NIP-Question. Default is 1 point`

* **`!nohead`**        `Toggles the possibility to use the NIP.db as NIP-Question source. Default is disabled (**Game-Admin** only)`
* **`!nipme`**         `Generates the NIP-Question for the current **Game-Master**`
* **`!skip_question`** `The **Game-Admin** could force another NIP-Question if a database-generated one is undesired`
* **`!vote skip`**     `Well, voting for any mate to skip any NIP-Question`

There are more commands and gimmicks which are not explained at this point.
Mostly because, surprising could be funny.
Just have a look or test it, and have fun:
