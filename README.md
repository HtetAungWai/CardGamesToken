# Card Tokens

A token bank and dealer rotation for card games with friends. Runs in the browser with no backend and no build step. Real money moves between people's bank apps, and this app keeps track of the tokens.

**Live app: [htetaungwai.github.io/CardGamesToken](https://htetaungwai.github.io/CardGamesToken/)**

Built with plain HTML, CSS and JavaScript in a single `index.html`, using [PeerJS](https://peerjs.com/) for browser-to-browser connections.

## The idea

- One person is the **host**. The host is also the **bank**: they hold the real money and the QR code.
- Everyone else is a **player**. Players buy tokens from the bank and bet them at the table.
- One player at a time is the **dealer**. Players bet against the dealer, and the dealer wins or loses to each player.
- Every token movement goes into a **payment log**. Nothing is edited silently.

## Languages

The app is available in English and Myanmar (မြန်မာ). Use the two buttons at the top of the page to switch. Each person picks their own language, and the choice is remembered on that device. Players in different languages can play at the same table.

## Quick start

1. The host opens the page, types a nickname, and taps **Create room**. The app shows a 5-character room code.
2. The host opens **Host desk**, uploads a screenshot of their bank QR, and sets the THB-per-token rate and the rounds-per-dealer number.
3. Friends open the same page, type a nickname and the room code, and tap **Join room**.
4. Each player buys tokens (see "Buying tokens"), then the game starts.

## Buying tokens

1. The player enters how many tokens they want in **The bank** and taps **Request tokens**. The app shows the amount to pay in THB.
2. The player scans the host's QR with their banking app and pays that amount.
3. The host sees the request in **Host desk**, checks their bank app, and taps **Payment received**.
4. The tokens are added to the player's balance and recorded in the log.

A player who runs out of tokens can buy again at any time.

## Playing a round

1. **Bets.** Every player except the dealer enters a bet and taps **Place bet**. A bet can't be more than the player's balance. Betting 0 removes the bet. A red chip appears on the table for each bet.
2. **Dealer marks results.** You play the real cards. Then the dealer picks a multiplier (x1, x2, x3 or x5) and marks each betting player as **Wins**, **Loses** or **Draw**. Once the dealer marks anyone, bets are locked.
3. **Settle.** The dealer taps **Settle round** after marking every player who bet.
4. **Payout.** The amount is the bet times the multiplier.
   - Player wins: the dealer pays the player.
   - Player loses: the player pays the dealer.
   - Draw: nothing moves.
5. The log updates, the round number goes up, and a +/- under each name shows how that player did in the last round.

The multiplier is chosen per player result, so the dealer can pay one player x3 and another x1 in the same round.

### Example

Bets: Mint 20, Boss 50. The dealer is Hawhaw, who put 30 tokens in the bank.
- Mint wins at x2: Mint should get 40, but the bank only holds 30, so Hawhaw pays 30 (shown in the log as "capped: bank limit").
- Boss loses at x3: Boss would owe 150, but only has 50, so Boss pays 50 (shown in the log as "capped: player balance"). The 50 goes into the bank.

## The dealer's bank limit

At the start of their turn, the dealer decides how many of their own tokens to put in the bank.
- The dealer types an amount under **Bank limit** and taps **Set bank**. It can't be more than the tokens the dealer owns.
- **Use all my tokens** puts the dealer's whole balance in the bank. This is also the default for each new dealer.
- The bank is shown in the middle of the table, so players can see how much the dealer can pay out.
- The limit can only be changed before the dealer marks the first result of a round.
- When a player wins, the payout comes out of the bank. When a player loses, the money goes into the bank.
- If a winning payout is bigger than what is left in the bank, the dealer pays only what the bank holds. The log marks this as "capped: bank limit".
- The tokens outside the bank are safe. The dealer can't lose them during that turn.

## Other payout limits

Nobody can go below zero tokens. If a losing amount is larger than the player's balance, the player pays only what they have. The log marks this as "capped: player balance".

## Dealer rotation

- The dealer changes every N rounds. N is **Rounds per dealer** in Host desk (default 5).
- The order follows the seat order in which players joined.
- Each new dealer starts with their whole balance in the bank, and can lower it with **Set bank**.
- The host can also tap **Pass dealer to next player** at any time. This clears any bets that are open.

## Fixing a wrong payment

The dealer of that round or the host can tap **Edit** next to a result in the log.
1. Enter the corrected result (w = player wins, l = player loses, d = draw).
2. Enter the multiplier (1, 2, 3 or 5).

The app does not change the old entry in place. It adds a **reversal** entry that undoes the wrong payment, then posts a new, correct entry. The old entry stays in the log with a line through it, so everyone can see what happened. Each result can only be reversed once.

## Cashing out

1. The player enters the number of tokens to cash out and taps **Cash out**. They can't cash out more than their balance.
2. The host pays the player back in real money through their bank app.
3. The host taps **I paid them**. The tokens are removed and the log records it.

## Payment log

Every buy-in, result, reversal and cash-out is recorded with the time, the round, the player and the tokens. The page shows the latest 100 entries. **Download log (CSV)** exports the full log, which is useful for settling up at the end of the night.

## Connection notes

- Game state lives on the host's device and is shared with players directly between browsers (PeerJS). **The host must keep the page open** while people play.
- If a player's page reloads, they can rejoin with the same nickname on the same device and keep their balance. A different device can't take over an existing nickname.
- If the host reloads or closes the page, they can tap **Resume your room** on the landing page, on the same browser, to bring the room back.
- Everyone needs an internet connection.

## Troubleshooting: "Room not found"

This message means the host's page isn't connected to the connection service right now.
1. Look at the host's screen. The header should say **Room is open: friends can join with this code**. If it says "Reconnecting...", wait a few seconds.
2. The host should keep the page open with the screen on. On a phone, switching to another app or locking the screen can disconnect the room. The app asks the phone to stay awake and reconnects by itself when you come back.
3. Check that the code matches exactly. The code never contains the letters I or O or the digits 0 or 1.
4. Make sure the host and the players opened the same, latest version of the page. Reload both pages after updating the files.
5. If it still fails, running the host on a computer is the most reliable option.

## Things to know

- The app can't see anyone's bank account. The host confirms payments by hand, so everyone is trusting the host.
- Tokens only exist inside the app. Keep the CSV log in case there is a disagreement.
- Gambling for money has legal limits in many places. Check your local rules and keep it a friendly game.

## Hosting on GitHub Pages

1. Put `index.html` and this README in the repository root.
2. In the repository, open Settings, then Pages, and choose "Deploy from a branch". Pick `main` and `/ (root)`.
3. After a minute or two, open `https://<username>.github.io/<repo>/` (for this repo: https://htetaungwai.github.io/CardGamesToken/) and share that link with your friends.
