# Launching Fur Fortune

A short plan for getting players and, after that, income. Nothing here is guaranteed: it is the order that costs least and teaches most.

## What the game can already do

| Need | Status |
|---|---|
| Play in a browser with no download or account | Ready. The whole game is `index.html` |
| Look good when a link is shared | Ready. Title, description and preview image tags are in the page (`press/social.png`) |
| Be added to a phone's home screen | Ready once hosted. `manifest.webmanifest` and the icons are in this repository |
| Let players spread it | Ready. Adoption certificates and postcards have a Share button that sends a line of text and the game's link |
| Take a tip | Ready when you have a link. Set `FUR_SUPPORT_URL` near the top of the script in `index.html` and a "Support Fur Fortune" card appears in the Store tab |
| Sell things or show ads on the web | Not possible yet. The Store is built to plug into a platform (an app store, Steam, or a games portal), and none is connected |

## Step 1: itch.io (about 15 minutes, free)

itch.io hosts browser games for free, has its own audience, and lets players pay what they want.

1. Create an account at https://itch.io and choose "Upload new project".
2. Kind of project: **HTML**. Upload `fur-fortune-itch.zip` and tick "This file will be played in the browser".
3. Embed options: **Click to launch in fullscreen**, and tick "Mobile friendly" with orientation "Portrait".
4. Pricing: **No payments** to start, or **Donate** with a suggested amount if you want tips from day one.
5. Cover image: `press/cover.png`. Screenshots: the six files in `press/`.
6. Paste the text below, publish, then copy your itch.io page address into `FUR_SUPPORT_URL` so the in-game tip card points there.

**Title:** Fur Fortune

**Tagline:** Rescue them. Get to know them. Find each one the right family.

**Description:**

> Run a little pet shelter that grows into a big one.
>
> Every rescue arrives with a name and a story. Spend time with them and you find out who they are: shy or brave, what they love, what worries them. Then a family walks in, and you decide whether this is the right home.
>
> Get it right and a postcard arrives a day later.
>
> - Named rescues with personalities you discover over real days
> - Families with different homes, and perfect matches to find
> - A scrapbook of every pet you have found a home for
> - 176 real cat and dog breeds to collect, and 56 mixed breeds
> - Outfits, upgrades, seven shelters and a real ending
> - Free. No download, no account, no ads

**Genre:** Simulation. **Tags:** idle, clicker, cats, dogs, cute, relaxing, pets, casual, incremental, cozy

## Step 2: watch what players do (the first two weeks)

Three numbers matter more than any feature:

| Question | Where to find it |
|---|---|
| How many people started the game? | itch.io analytics: "browser plays" |
| How many came back the next day? | Ask in the page comments and anywhere you shared it. Each rescue opens up after 2 and 20 hours and a postcard comes after a day, so there is a reason to return |
| Where do people stop? | Comments. Ask one question on the page: "What were you doing when you closed it?" |

Change the game from what you hear, not from guesses.

## Step 3: income, in order of effort

| Route | What it needs | What it can bring |
|---|---|---|
| Tips on itch.io | Nothing more than Step 1 | Small, but it is the first real money and proves someone will pay |
| Web games portals (CrazyGames, Poki and similar) | Their small code kit added to the game, and passing their review | A share of ad income. These portals bring far more players than a personal link |
| iOS and Android | A wrapper app, a paid developer account with Apple and Google, and the store purchases connected | The two purchases already designed in the Store tab: a time skip and permanent double earnings |
| Steam | Steam's one-time fee per game and a desktop build | Paid downloads or the same purchases, without ad rewards |

The game's Store is already written to work through a single connection point (called `FurBridge` in the code), so each route means writing that connection, not rewriting the game.

## What would hurt

- Buying ads before you know people come back.
- Adding more systems before strangers have played this version.
- Turning on purchases with random rewards. The game promises "every boost gives exactly what it says", and that promise is worth keeping.
