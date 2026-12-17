# Tend

A playful SwiftUI iOS app that encourages small daily habits for mental health. Finishing things on your daily list feeds a customizable companion creature that hops, reacts, levels up, and evolves over time.

Built live with Claude Code from a single prompt in my video on building iOS apps with AI agents. More at [cadekukk.com](https://cadekukk.com).

<p align="center">
  <img src="docs/screenshots/reward.gif" width="420" alt="Pip the companion on the Today screen: a habit is completed, hearts burst around it, it says Nice one and the XP bar fills.">
</p>

| Today | Look back | Wardrobe | Journey |
| --- | --- | --- | --- |
| <img src="docs/screenshots/today.png" width="200" alt="Today screen: Pip asleep in a beanie, level and XP bar, the weekly goal and the daily checklist."> | <img src="docs/screenshots/lookback.png" width="200" alt="Look back screen: a month calendar with a mood face on each day that had a check-in."> | <img src="docs/screenshots/wardrobe.png" width="200" alt="Wardrobe screen: Pip with a grid of body colors, one still locked."> | <img src="docs/screenshots/journey.png" width="200" alt="Journey screen: streak, total XP and weekly goal counts above the evolution path."> |

| First launch | Level up | Timeline |
| --- | --- | --- |
| <img src="docs/screenshots/hatch.png" width="200" alt="First launch: a speckled egg under the words Someone's about to meet you, tap the egg."> | <img src="docs/screenshots/levelup.png" width="200" alt="Level-up screen: Pip grinning under the word Evolved, with a card reading Level 12, Pip is now Radiant."> | <img src="docs/screenshots/timeline.png" width="200" alt="Look back in timeline mode: a search field, filters, and each day's check-in and three good things in a list."> |

These are the real app in the iOS Simulator (iPhone 17 Pro, iOS 26.5), filled with the made-up history the Debug build generates. The level-up screen was opened with `-levelup 12` on data that sits at level 9, which is why the bar behind it reads Lv 9. To get the same screens, see [Debug launch arguments](#debug-launch-arguments).

## Features

- **Daily checklist** with guided flows for feelings check-ins, one-minute breathing, and three good things
- **Companion** drawn entirely in SwiftUI shapes: idle blinking and breathing, pokeable and squishable, reacts to every completed task
- **Progression**: XP and levels, six evolution stages, a weekly goal (tend 5 days → +100 XP), and a visible "next unlock"
- **Wardrobe** of colors, eyes, patterns, and accessories that unlock with level
- **Look back**: month calendar with mood faces, per-day detail, month summary with mood chart, and a searchable timeline
- **Journey**: streaks, weekly goal history, and the evolution path

All data is stored locally on device in a JSON file. No account or network.

## Guided flows

Three of the starter habits open a short sheet instead of ticking off with one tap. Finishing the sheet completes the habit.

| Check-in | Breathing | Three good things |
| --- | --- | --- |
| <img src="docs/screenshots/checkin.png" width="200" alt="Check-in, first step: Pip asks How are you, really? above five mood faces from Rough to Great and a Continue button."> | <img src="docs/screenshots/breathe.png" width="200" alt="Breathing, before starting: Breathe with me, six slow breaths, about a minute, with Pip inside a dotted circle and a Start button."> | <img src="docs/screenshots/gratitude.png" width="200" alt="Three good things: three empty numbered fields with prompts and a Keep these button."> |

- **Check-in** (20 XP) has three steps: pick a mood from Rough to Great, pick any words that fit from a list ordered to suit that mood, then add an optional note. If the mood is Rough or Low, the note step also shows a card with buttons to call or text 988. The entry is saved to Look back.
- **Breathing** (15 XP) runs six breaths of 4 seconds in and 6 seconds out, one minute in all, with a dot for each breath. It can be stopped and restarted.
- **Three good things** (15 XP) stays locked until all three fields are filled in, then saves them to Look back.

These screenshots were opened with the `-flow` launch argument from [#1](https://github.com/cadeKukk/tend/pull/1), on the same made-up data as the ones above.

## How progression works

Each habit gives XP once a day. The feelings check-in gives 20, breathing and three good things give 15 each, and every other habit gives 10, so the eight starter habits add up to 100 XP a day.

Going from one level to the next costs 60 XP at level 1 and 20 more at each level after that.

| Level | Total XP | Unlocks |
| --- | --- | --- |
| 1 | 0 | Seedling. Mint, Peach and Sky colors, Round and Button eyes |
| 2 | 60 | Belly pattern, Bow |
| 3 | 140 | **Sprout**, Butter color |
| 4 | 240 | Sparkly eyes, Beanie |
| 5 | 360 | **Budding**, Freckles pattern |
| 6 | 500 | Lilac color |
| 7 | 660 | Glasses |
| 8 | 840 | **In Bloom**, Spots pattern |
| 9 | 1,040 | Rose color |
| 10 | 1,260 | Starry eyes |
| 11 | 1,500 | Headphones |
| 12 | 1,760 | **Radiant** |
| 14 | 2,340 | Midnight color |
| 16 | 3,000 | **Legendary**, Crown |

Bold names are the six evolution stages. Levels keep going past 16, with nothing further to unlock.

- **Weekly goal**: a day counts as tended once three habits are done (or all of them, if the list has fewer than three). Five tended days in a week give 100 bonus XP. Undoing a habit so the week drops below five takes the bonus back.
- **Streak**: any day with at least one habit done counts. A day that hasn't had one yet doesn't break the streak until it ends.

These numbers are in `Tend/Model/Progression.swift`, `Models.swift` and `AppStore.swift`.

## Getting started

You need a Mac with Xcode 16 or later. The app targets iOS 17+.

1. Download the code: click **Code → Download ZIP** above and unzip it, or run

   ```sh
   git clone https://github.com/cadeKukk/tend.git
   ```

2. Open the project:

   ```sh
   cd tend
   open Tend.xcodeproj
   ```

3. Pick an iPhone simulator from the device menu at the top of Xcode and press ⌘R.

### Run it on your own iPhone

A free Apple ID is enough. No paid developer account is needed.

1. In Xcode, select the **Tend** project, then the **Tend** target, then **Signing & Capabilities**.
2. Under **Team**, choose your Apple ID. Add it first under **Xcode → Settings → Accounts** if it isn't listed.
3. Change **Bundle Identifier** from `com.cadekukk.tend` to something unique to you, like `com.yourname.tend`. Xcode won't sign an identifier that's already registered to someone else.
4. Plug in your iPhone, select it as the run destination, and press ⌘R.
5. The first time, turn on **Settings → Privacy & Security → Developer Mode** on the iPhone, and trust your developer profile under **Settings → General → VPN & Device Management**.

Apps signed with a free Apple ID stop opening after 7 days. Press ⌘R again to reinstall it.

The Xcode project is generated from `project.yml` with [XcodeGen](https://github.com/yonaskolb/XcodeGen). After adding or removing files, regenerate it:

```sh
xcodegen generate
```

## Project layout

| Folder | Contents |
| --- | --- |
| `Tend/App` | App entry point and tab bar |
| `Tend/Model` | Data store, levels and unlocks, companion lines |
| `Tend/Creature` | Companion drawing, accessories, particle effects |
| `Tend/Components` | Theme colors, chunky buttons and cards, shared views |
| `Tend/Screens` | Today, Look back, Wardrobe, Journey, level-up, hatching |
| `Tend/Flows` | Check-in, breathing, and gratitude sheets |

## Debug launch arguments

Debug builds accept these in **Edit Scheme → Run → Arguments** for quickly reaching any state:

| Argument | Effect |
| --- | --- |
| `-reset` | Start fresh from the egg |
| `-demo 9` | Replace all data with random history at about level 9 (weekly bonuses can add a level) |
| `-look rose,sparkle,belly,beanie` | With `-demo`: body, eyes, pattern, accessory |
| `-tab 2` | Open a specific tab (0–3) |
| `-levelup 12` | Show the level-up celebration |
| `-autotap 3` | Complete the habit at that index on launch |
| `-lookback timeline` | Open Look back in timeline mode (or pass days ago) |

`-demo` makes new random data on every launch that includes it, so launch once with `-demo 9 -look rose,sparkle,belly,beanie`, then relaunch with only `-tab` to see the same data on each screen.

## License

MIT. See [LICENSE](LICENSE).
