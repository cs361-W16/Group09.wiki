**Card 1:** As a user, I want the ability to move cards into empty stacks, to progress in the game.

I- This would rely on another feature to put cards on the stacks (which is required) so the ability to move cards is independent in the since that you would need it to actually play the game or else you will be in situations where you have two empty stacks and two stacks full of cards that you cannot remove because those two stacks holds cards that cannot be removed.

N- It is negotiable because although the user won't be able to move stacks at will, when the chance presents itself (is empty) they can decide to move a card there to help them clear more cards.

V- Extremely valuable since no user wants to play this game by only using less than 4 stacks since they would be stuck with a stack with a large pile of cards.

E- Moving a card onto another stack is not hard to implement but giving the user a choice to choose which cards they want to move is a more complex, since we are limiting there options we can implement this feature faster once we have other features built in to work with this efficiently.

S- The feature is small enough to be implemented, even scalable if we were to increase the number of stacks from 4 to lets say 10.

T- We can test this feature by making sure we can move cards into empty stacks which we can do by dealing out 3 cards at first and then try moving a card into teh 4th empty stack.


**Card 2:** As a user, I want the game to end when there are only aces on the board, so I can win.

I- Requires a lot of other features to work but being able to win the game in itself is also required and independent of the rest of the features since the winning condition is so rare the user will ever see it, but when they do they should be rewarded (screen print out) for it.

N- The user may not always win, but it adds a point to playing the game, because what is the point of playing if you know you'll never win.

V- Valuable to the user since it gives the player a goal in the game, versus just drawing cards until they have no more and start a new game.

E-There is only one condition to win so we can implement this as a last feature.

S- Small enough that we can create two possible ways to win, either all aces in the first draw or the user ends with only aces after the last draw and removal from the deck.

T- We can test this by artificially making the first draw be all aces and test if a win message is printed out.


**Card 3:** As a user, I want to deal four new cards whenever I want to progress in the game.

I- Requires us to have a deck in place so that the feature can draw from it but the deck is required for the game so it doesn't require other features to actually work, it just needs to draw four cards from the deck every time it is clicked.

N- Required to actually play the game because only one possibility (highly unlikely) where the user wins on the first draw, so this enables them to play the game through by having fresh stock to use.

V- Valuable to progress in the game.

E- We would need to pull the cards out of the deck after we shuffle the deck and making sure it stops after drawing 52 cards (12 draws) which is should take a couple hours to figure out depending on how our board is setup.

S- Just drawing four cards is a small feature in it self.

T- We can test this by just initially running the game since it will require four cards to be drawn in the first place.

**Card 4:** As a user, I want to see which cards are on top of each other so I can plan ahead. 

I - This feature is dependent on the ability to draw cards and is more of a helper feature that allows the user to be smart about there moves.

N- We can start off by being able to show one card below the user and scale up as we finish the feature.

V- Valuable to the user to be able to make smart choices increasing there probability of winning.

E- We can combine this feature with the ability to draw so that we can see changes on the fly so it would take longer to create the draw feature but it would save time on this feature.

S- Having the user view all cards that have been placed is a small feature.

T- We can test this by drawing multiple rounds of cards and being able to see all the value and suits of each card already played before the last draw.

**Card 5:** As a user I want to be able to start a new game so I can play a new game.

I- Independent of everything since it is required to actual start/reset the game.

N- Non-negotiable since it is the only way for the user to play and something that a game maker has to implement to actually call it a 'game'.

V- Required to play.

E- Clearing the board and starting fresh should not take us very long to finish >1 hour.

S- Small since it is basically just setting 0's to everything already on the board.

T- If the user can start playing that means it is working, and they can reset the game at anytime once they have decided that they want to play a new game instead.

**Card 6:** As a user, I want to remove lower value cards if a higher value card of the same suit is already on a stack, so I can remove it.

I- Requires the cards to be drawn so that it can give the user the option to remove cards and a deck that has already been established with a value and suit, depends on at least two features, but those two features being necessary to play.

N- The user shouldn't be able to remove a card at will so we will only allow moves per the rules of the game.

V- Required to play or else the user will just draw cards 12 times and quit.

E- A little more complex because we would have to adjust for different values and suits but once our deck has been established we can just point to the correct values and suit to allow user to remove cards which should take about the same amount of time to setup the deck.

S- Larger than other features since it is piggybacking off of two other features but not that big since we only have to deal with 4 stacks of cards.

T- Once the game is up and running we can test for the ability to remove cards by setting conditions that would have a Ace of Hearts with a 4 of Hearts, and the option should allow the user to remove the 4 of hearts.

**Card 7:** As a user, when I remove a card, increase my score by 1 so that I can track how well I am playing the game.

I- requires cards to be removed to actually score the game so it depends only on that one feature, scoring just gives the user feedback on how they are progressing.

N- Point's are not that big of a deal if the user is only aiming for four aces, but after losing 90% of their games points will start to matter since they can gauge how they are doing not by wins but by points so we can adjust the value of points depending on how much it means to them.
it

V- Valuable to 99% of users if they are not winning, not valuable if they are the 1% of user that win the game.

E- Once we have our remove feature implemented we can just add this on top of the remove feature to add points when the user removes a card so it should not take too much time to implement once we have the remove feature implemented.

S- So small we could omit if we could, but it gives the user hope and thats what really matters.

T- Add points per card removed, testable.
