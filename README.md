# Fur Fortune

An idle clicker about running a pet shelter. Tap the pet, adopt cats and dogs, buy upgrades, mix breeds, open cases of outfits, find families on Adoption day, and move to bigger shelters until you open the Forever Home.

## Play it

The whole game is one file, `index.html`. There is nothing to install or build.

- **On your computer:** download `index.html` and open it in a browser.
- **On the web with GitHub Pages:** in this repository go to Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, and save. After a minute or two the game is live at `https://<your-username>.github.io/<repository-name>/`.

## Saving

Progress is saved in the browser on the device you play on. The Shelter tab has a save code you can copy to back up your game or move it to another device. Adoption progress, the adoption book, shelter reputation and secret achievements are all part of the save and travel in the save code.

## Overhaul progress

The game is being improved in rounds against a twelve-part brief. Each round is tested by running the real game before it ships.

### Round 1 (done)

| Area | What changed |
|---|---|
| Living shelter | Daily weather by season (snow, rain, petals, falling leaves, fireflies) and a string of lights in December |
| Living shelter | Pets on the lawn take breaks to nap, eat or drink from a bowl, or play with a ball |
| Pet on screen | Dozes off when left alone, wakes when tapped, hops when the shelter grows |
| Adoption | Every pet you send home has a name and one of eight personalities, shown on a profile before you decide |
| Adoption | Families may hope for a personality; a perfect match counts extra and gives a gem |
| Adoption | Rare family visits that count triple |
| Adoption | A certificate for every adoption, kept in an adoption book |
| Adoption | Shelter reputation: up to ten stars, each worth +4% treats, with a bigger waiting room and faster visits |
| Adoption | Postcards from past adoptees (reworked in round 2) |
| Sound | An adoption fanfare, with a longer one for a perfect match |
| Saves | Adoption and secret-achievement progress moved into the main save, so save codes carry them |
| Wording | "Hire" is now "Adopt" in the game text itself |

### Round 2 (done): pets are individuals

This round answers a playtest review whose main criticism was that pets were treated as inventory, with a name assigned only at the moment they left.

| Area | What changed |
|---|---|
| Rescues | Individual pets arrive in your care with a name, an arrival story, a personality, something they love and something that worries them |
| Getting to know them | Spending time reveals one thing per visit. The second needs 2 hours in your care and the third needs 20, so a pet opens up over real days |
| Homes | Every family has a kind of home (small kids, a quiet flat, a dog, a cat, a garden, always travelling) |
| Perfect match | A rescue sent to the home they love counts extra, pays double and earns gems |
| Never a bad home | A home that would worry a rescue is refused. If you did not know yet, the pet hides and you learn why. Nothing is lost |
| Postcards | A day after a rescue goes home a postcard arrives, written from their personality and new home. Perfect matches send a second one later |
| Scrapbook | Every adoption keeps its certificate and postcards |
| Lawn | Rescues you are caring for walk past with a name tag |
| First minute | A new player meets their first rescue straight away |

### Round 3 (done): faces and the first ten minutes

| Area | What changed |
|---|---|
| Pet art | Each of the 16 main breeds has its own expression: brows (perky, soft or grumpy) or half-closed lids for the smug and sleepy ones |
| Pet art | Soft cheek blush on every pet, and ears that twitch now and then on the pet on screen |
| Early game | A simulated new player (4 taps a second for 3 minutes, then 1) used to go from 13 seconds to 4.5 minutes without a new upgrade. The first breed upgrades and the first two level upgrades were repriced to fill that gap |
| Early game | In the same simulation the Corgi now arrives at 7.2 minutes instead of 9.4, with 11 upgrades bought in ten minutes instead of 6 |

### Round 4 (done): the first rescue is the front door

No new systems. This round is about what a stranger sees in the first minute.

| Area | What changed |
|---|---|
| First ten seconds | A new player is greeted by their first rescue ("Meet Olive"), says hello and learns one thing about them straight away |
| Quieter start | The news ticker waits for 25 taps and the harmony meter waits for the first cat and dog. Nothing is removed, it just arrives later |
| Named, not counted | The bar and the yellow button show the rescue's face and name ("Olive is in your care") instead of a count |
| A reason to come back | When a rescue has settled in enough to open up more, the game says so and the button shows a badge |
| One welcome | The first family now announces itself with a message instead of a second pop-up |
| Families | A family can ask for a breed you only have as a rescue |

### Round 5 (done): ready to be shared

| Area | What changed |
|---|---|
| Sharing | Adoption certificates and scrapbook pages have a Share button: a line of text and the game's link |
| Link previews | Title, description and a preview image for when the link is posted somewhere |
| Home screen | A web app manifest and icons, so a phone can add the game to its home screen |
| Tips | An optional tip link (`FUR_SUPPORT_URL`) that adds a "Support Fur Fortune" card to the Store tab |
| Launch kit | `LAUNCH.md`, a cover image, six screenshots and `fur-fortune-itch.zip` for an itch.io page |

### Still to do

| Brief part | Planned work |
|---|---|
| 2 Visual design | Pet art pass (expressions, breed details), menu and card polish |
| 3 Shelter | Unlockable decorations, visible shelter upgrades per tier |
| 4 Progression | Pet happiness, rescue milestones, pacing audit |
| 5 Collection | Album cards, completion rewards, seasonal and legendary pets |
| 7 Economy | Full cost and pacing audit of the 130 upgrades |
| 8 Prestige | Prestige milestones, modifiers and challenges |
| 9 Outfits | Wardrobe navigation, previews, seasonal outfits |
| 10 Minigames | New activities beside Treat toss and Adoption day |
| 11 Events | Seasonal and holiday event framework |
| 12 Sound | Wider sound and animation pass |

## Files

| File | What it is |
|---|---|
| `index.html` | The complete game: page, styles, artwork and code |
| `README.md` | This page |
| `LAUNCH.md` | A plan for getting players and income, with store page text |
| `fur-fortune-itch.zip` | The game packaged for upload to itch.io |
| `press/` | Cover image, link preview image and screenshots |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Lets a phone add the game to its home screen |
