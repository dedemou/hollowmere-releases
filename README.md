# Hollowmere: tester downloads

Alpha testing my game. **Current build: 0.128** (2026-12-24)

## Download
- **[Hollowmere-Setup.exe](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Setup.exe)** (88 MB): the installer. Start here. Already have an earlier build? Run it: it updates the game and keeps your village and the downloaded model.
- [Hollowmere-Windows.zip](https://github.com/dedemou/hollowmere-releases/raw/main/Hollowmere-Windows.zip) (101 MB): the same game without an installer.

All release notes: [RELEASES.md](RELEASES.md)

## What's new in 0.128

What's new since 0.78.1. This is the biggest update so far: the village now grows, builds, votes, ages and can come along with you.

**Already playing?** Your village carries on. From its second year people start to age, and the very old can die. If you'd rather they didn't, turn it off in Settings before then (see "The years pass").

#### Your friend
- **Ask your friend for things**, in your own words or from a list: fetch wood, water every morning, harvest, sell, buy seed, take a present to somebody. They tell you their plan first, then come back with the result.
- **Several jobs in one go:** "harvest the radishes, sell them, and buy seed with the money". Or give a goal, such as "get us ready for winter".
- **"Follow me."** They come along everywhere, fight beside you, help you chop and mine, and carry you home if you faint.
- They choose their own afternoons, and can tell you why.
- Max and Scott have new personalities, jokes and battle cries.
- You can also start a game **without** either of them.

#### Villagers help, and need help
- **Ask any grown villager for a hand** on the farm or in the village. They say yes, name another day, or say no with the real reason.
- **Take them along.** The brave come into the woods, fight with their own weapons and go down the mine with you. Give them swords, bows and coats.
- **Expeditions:** put up a notice by the trail arch and set out with up to six villagers.
- **Their offers are real jobs.** Pump the bellows, knead dough, clear tables: 25 small jobs with pay.
- **They have needs of their own** and may come to you about them.
- **Shout** with **H** (D-pad left). "Fire!" brings people running, if they believe you. False alarms cost you.
- They notice hard work, watered gardens, mended fences, and you standing in their house at midnight.

#### The village grows
- **A village meeting** on the last day of each season. Everyone votes, and you can talk people round.
- **New buildings.** Ask for a healing house, schoolhouse, watch house, study house, storehouse, covered market, a garden or a new home. The village votes, pays and builds it, and can vote to pull it down again.
- **New families** come to look, stay at the Drowsy Heron, and decide whether to move in. You can help them make up their minds.
- **Things wear out** from the second year unless somebody looks after them.

#### The years pass
- From the second year everyone gets older. Children grow up and choose a trade, old hands teach their work to somebody new, and the village chooses its next elder. That could be you.
- **Weddings, births and adoption**, for villagers and for you.
- People who grow very old can die. The village buries them, and remembers them.
- **Name an heir** and carry on playing as them.
- **Stories change in the telling**, and the best become legends on the Heron's wall.
- Settings has separate switches for how fast people age, whether the old die, whether villagers marry and have children, how fast things wear, and how much stories change.

#### Your farm
- **Six kinds of land** to choose from in a new game: the old smallholding, wood's edge, stone field, water meadow, shore, and a ring of standing stones.
- **Chests**, and a choice of pack size in a new game.
- **Twenty decorations** to make: fences, paths, lamps, benches, a well and more.
- **Wild seeds** that grow into a surprise.
- **Eight kinds of dog and eight of cat.** Keep your pet's bowl filled and you hit a little harder.

#### Everyday life
- Villagers have **real conversations** with each other, and say hello as they pass.
- **Tables in the square and a much bigger Heron.** People sit, order and are served. So can you.
- **Everyone has a signature moment,** a short scene of what they're known for. Ask Pip about the map.
- **Village adventures:** somebody lost, a bad fall, a hurt sparrow, apple thieves.
- **Elder Vane's two chairs** settle quarrels, yours included.

#### Easier to play
- **Go back to your last rest** after a serious mistake, up to three times in a village.
- **A new skill, Stamina:** hard work raises your energy. Each swing of a tool now costs just 1.
- Tools are swung with the whole body, and the right way up.
- **Readable thought bubbles** and a choice of fonts (Settings > Text and display).
- **G** (D-pad up) puts away what you're holding.
- **F2** now works everywhere, talks included. It saves a picture and a report in the Flagged events folder (Esc > Flagged events folder).
- Long talks stay quick, and suggested replies fit the conversation better.

#### Still in progress
- **Much of this is new and hasn't been played with the villagers' real model yet**, only tested by script. If somebody says something odd, press F2: that's the most useful thing you can send.
- Some art is temporary, including the new buildings, some pets and work motions, villagers' weapons, and Pip, Nell and Corin grown up.
- Carrying on as your heir can't be undone.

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
- Press **F2** when something looks wrong (or great), also in the middle of a talk. It saves a picture and a short report. Press Esc, then **Flagged events folder**, to find them, and send that folder. The reports include what you typed to villagers.
- If the villagers never wake up, send `chat.log` and `embed.log` from the `llm` folder where the game is installed.

Uninstall from the Start menu (Hollowmere > Uninstall) or from Windows Settings > Apps.

Licences: llama.cpp (MIT), Google Gemma 4 E4B (Apache 2.0, quantised by Unsloth), nomic-embed-text v1.5 (Apache 2.0). The model files are downloaded from their own sources.

SHA-256
- Hollowmere-Setup.exe `18fbb68d1451fd7cec37c42bde90548774daf8f84d446429a70948678786ca96`
- Hollowmere-Windows.zip `6d60c35d3a8ca1f59578ed9056b5733eb798faed02410999d328c5cd1aafbc9a`
