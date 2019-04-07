# Short description
Our goal is to create an online version of the famous Cards Against Humanity table top game. Players should be able to create rooms, join them and play with their friends or any other people.

# Functional Requirements
## FR01 - Landing page
The app must have a landing page, containing the following:
- a short description of the game
- a way to navigate to the room creation page
- a way to join any public room
- a way to enter any private room where the player joined already
- reference to the original game

## FR02 - Room creation
The app must have a way to create new rooms
- set it's name.
- set how many white cards are dealt to the players
- set it's publicity.
  - public will be listed on landing page
  - unlisted can only be accessed by having it's url

## FR03 - Joining a room
You can enter a room by selecting it on the landing page or navigation to it's url from your browser.
Entering a room will prompt a username selection, if you dont have a user token for the room.
This will store a user token containing the selected name, the generated user's id and the room's id and name.
After joining the player will be able to play in the next round.

## FR04 - Inactivity
Exiting the browser will set the user inactive and the game will not deal cards or wait for them.
If the player didn't gave an answer in time the player is set to inactive and redirected to the landing page.

## FR05 - Leaving a room
Pressing the "leave room" button will destroy the user token and redirect to the landing page

## FR06 - Destroying a room
If there are no players left in the room, the room should be destroyed.

## FR07 - Game cycle, game view
The players are dealt X amount of white card.
At first a randomly selected player will be the Card Czar.
After every player selected their answers the Card Czar finaly gets to see them.
The Card Czar then selects a winner pile.
The winner gets a point and will be the next Card Czar.
Each player is dealt enough cards to top it of to X amount.
There should be a list of players in the room with indications of how many rounds are won, who is the Card Czar and who are waiting for the next round.

## FR08 - Player view
Players should see the round's black card and his white cards.
Should be able to place their answers.
Should see a timer which if runs out the player is marked inactive.

## FR09 - Card Czar view
The Card Czar should see the round's black card.
Should see who did and who didn't gave an answer yet.
After every player finished placing cards the Card Czar must select a winner in the given time.
If he doesn't the Card Czar is marked inactive.
The round will finish:
	a) without a winner, white cards are lost, player with most points(and in ascending order by name) gets to be Card Czar
	b) without a winner, white cards are given back, player with most points gets to be Card Czar
	c) with a poll from the active players. The answer (or answers in a tie) with the most vote wins.
His cards should be "put away" for more space on screen.

# Extras
## EX01 - Spectator view
- A page that always shows what the Card Czar can see. A way of displaying the game in a room.
	https://cardsagainstbank.bme.hu/room_url?spectator=true

## EX02 - Discarding hand
I have two possible version in this, but in both scenario you are only allowed to initiate discarding cards before the round's winner becomes the new Czar and draws a black card.
- Decided by the Card Czar's last word: If a player want to discard some cards, he shall ask the Czar to allow it.
- Decided by voting: If a player wants to discard some cards, he starts a voting between the other players. If the majority votes yes, all players can discard a number of cards agreed upon while voting.

## EX03 - Double down
User signals the others that he wants to place two answers in the current round.
Other players can vote for it too.
The Card Czar will see how many votes support it but the final word is his in allowing or denying it.
If the Card Czar allows it, the players can give two answer for the round and two winner should be selected by the Card Czar.

## EX04 - Other Decks
Importing other decks to the game selectable at the room creation view.

## EX05 - Custom cards and Monthly Extension Pack
Adda page where players can add custom white or black cards to a pool.
The pool will be visible to every player where they can vote(like or dislike) them.
Each month the top X amount of cards are placed in the Montly Extension Pack which can be added to any new room.

## EX06 - Blank cards
A játék elején kiadunk minden játékosnak X üres lapot, amire saját ötleteket írnak és ezek is bekerülnek a szoba paklijába.