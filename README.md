# Keeping It Kayfabe Pick'em

Season-long prediction sheet for WWE premium live events, for the Keeping It Kayfabe watch-alongs. Hosted on GitHub Pages, with picks stored in Firebase Firestore so everyone with the link sees the same scoreboard live.

## Files

- `index.html` is the whole site: the match cards, scoring, season standings and the Firebase connection.
- `firestore.rules` holds the database security rules. Paste them into Firebase console → Firestore Database → Rules → Publish.

## Adding the next event

Add an entry to the `EVENTS` array in `index.html` with its matches and props. Ladder matches are worth 3 points, Last Man Standing 2, everything else 1. Event ids must be lowercase letters and digits.

## Confidence events

Set `confidence:true` on an event to make it a confidence round: each host ranks every match from 1 to the number of matches, using each number once, and a correct pick earns its rank (wrong picks earn 0). Prop bets keep their fixed points. Picking a number a host already used swaps the two matches.

## Data layout (Firestore)

- `events/<eventId>`: `{ results: { matchId: winningOptionIndex } }`
- `picks/<eventId>-<host>`: `{ sel: { matchId: pickedOptionIndex, c_<matchId>: confidenceRank } }` (host 0, 1 or 2, in the order shown on the scoreboard; the guest seat is below)
- `season/settings`: `{ names: [host1, host2, host3] }`
- Guest of the month (fourth seat): picks at `picks/guest<eventId>-0`, name at `picks/guestname-0` as `{ sel: { _name } }`. This fits the existing rules, so event ids must stay 11 characters or fewer.
