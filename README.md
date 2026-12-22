# Hollowmere: tester downloads

Alpha testing my game. **Current build: 0.78.1** (2026-12-22)

## Download
- **[Hollowmere-Setup.exe](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Setup.exe)** (81 MB): the installer. Start here. Already have 0.62? Run it: it updates the game and keeps your village and the downloaded model.
- [Hollowmere-Windows.zip](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Windows.zip) (94 MB): the same game without an installer.

All release notes: [RELEASES.md](RELEASES.md)

## What's new in 0.78.1

What's new since 0.62, the first tester build.

#### Start a new game your way
- **New game** on the start screen: play Max, play Scott, or make **a character of your own**.
- **Character creator:**
  - 3 builds, 24 skin tones and 28 hairstyles, plus beards, glasses and freckles.
  - Tops, coats, trousers, shoes, hats and scarves, in any colour.
  - Choose she, he or they.
  - Name your farm, pick a favourite thing, and choose a dog or a cat and its coat.
- **What you wear counts.** Each villager likes some styles and dislikes one, and says so when you first meet.
- **A new intro:** Elder Vane's letter, a look at the village, then you and your friend walk in from the valley road.
- **First impressions.** Every villager reacts to you in their own way, and word gets round. When two of them hear very different things, they may argue about you in the square.

#### Your friend lives in the village
- Whichever of Max and Scott you don't play has a life of their own:
  - They farm a patch of their own and water your crops too.
  - They spend afternoons foraging, mining or fishing.
  - They sell at Pell's counter, take requests from the board and give villagers gifts.
- They talk through the model as an old friend who remembers your talks. A button in the talk window lets you hand things over.
- They ask before buying anything you share, and never take your story favours.
- **C** swaps which one you play. Settings can turn your friend's life off.

#### Villagers feel more alive
- They **remember for good** what they lived through (fires, quarrels, festivals), each in their own way.
- They have moments with each other: lessons, praise, small gifts, comfort, children's games.
- Each villager works at their own spot with the right tools: Hetta at the millstones, Wenna kneading, Bram brushing the horses. Watch Bram when they think nobody's looking.
- Meals are actually eaten.
- **Misunderstandings can be put right.** Explain what really happened, or say "ask Lise, she was there", and they'll check. If you were telling the truth, they'll say they were wrong and the rumor stops.
- Fewer repeats in greetings and letters, and small talk that fits the time of day.

#### New favours and consequences
- **Rain in the Still Water:** Sister Maren needs help with the shrine's leaking roof.
- **Pay Osric Pell back on time:**
  - He writes to you when the loan comes due.
  - Late fees grow each week.
  - Half your shipping money goes to the debt until it's cleared.
- Rowing Maren out to the isle is now a short scene you play through.

#### Looks and sound
- **A wider view** outdoors, with four zoom levels (mouse wheel, or + and -).
- **Shadows** move with the time of day. A moon goes through its month, and full-moon nights are lighter.
- Hearths and the forge flicker.
- Tools sound like what they hit, and birdsong changes with the season.
- Softer footsteps indoors (no more ticking).
- Running looks like running.
- Chimneys reach the ceiling, the inn's stairs run along the wall, the Corlands' wall goes round their yard, and stepping stones cross the woods' brook.

#### Fixes from playtesting
- Villagers walk out of the door instead of vanishing.
- Quarrels are rare.
- E does what you face.
- You don't get stuck on corners, and buildings turn see-through when you're behind them.
- Only one pet.
- Shop windows, the journal and the chronicle work properly.
- The game pauses when you switch windows.
- Villagers can't give away animals or coins just because you asked.
- Many wording fixes.

#### Still in progress
- Some art is temporary until it's redrawn: hairstyles, a few work motions, the bird's nest, chimneys and stairs.
- Your own character doesn't have tool swings yet.
- Not in this build: your friend asking you for things (coming next).


## Install
1. Download **Hollowmere-Setup.exe** above and run it. It needs no admin rights and adds a desktop shortcut.
   - If Windows shows "Windows protected your PC", click **More info** and then **Run anyway**. The installer isn't signed.
   - Prefer not to install? Download **Hollowmere-Windows.zip** instead, unzip it and run `Hollowmere.exe`.
2. On first start the game asks to download the villagers' model: about **4.3 GB, once**, with a progress bar. If it gets interrupted, it carries on next time.

## What you need
- Windows 10 or 11, 64-bit, and about 6 GB of free disk space.
- Best: a graphics card with 6 GB or more of video memory (NVIDIA, AMD or Intel). Replies then take about a second.
- Without one, it runs on the processor. That's slower (5 to 20 s a reply); 16 GB of RAM is recommended.

## Reporting problems
- F2 flags a moment in the session record, kept in `%APPDATA%\Godot\app_userdata\Hollowmere\logs`.
- If the villagers never wake up, send `chat.log` and `embed.log` from the `llm` folder where the game is installed.

Uninstall from the Start menu (Hollowmere > Uninstall) or from Windows Settings > Apps.

Licences: llama.cpp (MIT), Google Gemma 4 E4B (Apache 2.0, quantised by Unsloth), nomic-embed-text v1.5 (Apache 2.0). The model files are downloaded from their own sources.

SHA-256
- Hollowmere-Setup.exe `9a3bf9a4dc0bdc0fd657ad664a7510f6bbf3a60cdb7748078db900b4f1410086`
- Hollowmere-Windows.zip `72251d706825a45bbed048ff2c69e09399e076f2e76ee16c7315da1359a95e83`
