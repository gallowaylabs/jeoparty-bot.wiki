Have you been made a moderator in a Jeopardy Bot! enabled channel? If not, this guide probably won't be very useful for you, but feel free to read on if you so desire. 

Moderators may adjust a number of aspects of the game state in a particular channel. Such changes include canceling a game in progress, skipping a clue, and adjusting player scores. We'll break down how to carry out such actions in the following sections. For the sake of conciseness, this guide will assume that the bot's username is "trebek", so for any example that starts with "trebek" you should replace that name with the username of your bot. 

## Cancel Game Currently In Progress
To cancel a game currently in progress, say `trebek cancel game`. All points that players earned in the game (if any) are retained. A new game may immediately be started with `new game`. 

## Skipping a Clue
To skip a clue, say `skip clue` or simply `skip`. This has no effect if there is no active clue. 

## Adding More Moderators
To add a moderator to the current channel, say `add moderator @username` where `@username` is the player's username (tab completion after an @ works best). 

## Removing a Moderator
To remove a moderator from the current channel, say `remove moderator @username` where `@username` is the player's username (tab completion after an @ works best). This command has no effect if the user is a global moderator. 

## Adjusting Player Scores
Adjusting player scores can be accomplished in two ways: by adding a reaction to the correct answer or by the `judges adjust <player> <amount>` key phrase. 

### Correct Response Marked as Incorrect
If a player's response was marked as incorrect but was actually correct (it can happen in any number of ways), add a :white_check_mark: (white_check_mark) reaction to the message. The player's score will be increased by twice the value of the clue (1x for answering correctly and 1x to make up for the points lost for originally being marked incorrect) while all players who answered subsequently will have their scores increased by the value of the clue (since they should not have lost points in answering a solved clue). The following example should help illustrate how this works:

**Trebek**: **music the kids love for $100** The originators of rap were people in this profession, called spinners

**Matthew**: what are DJs

**Trebek**: Sorry @matthew, that is incorrect. Your score is now $900

**Hannah**: what are MCs

**Trebek**: Sorry @hannah, that is incorrect. Your score is now $400

**Trebek**: Time is up! The answer was: disc jockeys

**Matthew**: 😑

To remedy this situation, a moderator would add a :white_check_mark: (white_check_mark) reaction to Matthew's response "what are DJs". The bot would then adjust Matthew's score by +$200 and Hannah's score by +$100. 

### Incorrect Response Marked as Correct
If a player's incorrect response was marked as correct (a situation that can arise when the answer fuzzing is too lenient), a moderator should add a :negative_squared_cross_mark: (negative_squared_cross_mark) reaction to the incorrect answer. This will remove twice the value of the clue from the player (1x for answering incorrect and 1x to make up for the points gained for originally being marked correct). If another player responded with the actual correct answer and you wish to award them points for doing so, continue reading the next section. 

### Manual Score Adjustment
Not every situation is covered by the reaction adjustment system. In this case, the direct score adjustment method should be employed. To do this, say `judges adjust @username amount` where `@username` is the player's username (tab completion after an @ works best) and `amount` is the positive or negative amount to adjust their score by. 
