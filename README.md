# Sparking! ZERO VR

A free VR mod for [DRAGON BALL Sparking! ZERO](https://store.steampowered.com/app/1790600/) on PC (Steam). Play it in first person, in VR: you see through your character's eyes, and your hands are their hands.

This is the full release. Play the game's offline modes in VR as any character, or fight a friend, each in VR on your own PC. It covers the base game and five DLC packs: HERO OF JUSTICE, both DAIMA character packs, Shallot and Super Limit-Breaking NEO.

**Watch it:** [Goku vs Vegeta in first person](https://www.youtube.com/watch?v=0jGkB9DC5XU) on [YouTube](https://www.youtube.com/@pillowforge).

> **Never in the game's online modes.** Bandai Namco has announced bans for mods in online play, so the mod switches itself off there.
> To fight a friend, use [Linked versus](#linked-versus-you-and-a-friend-new), which doesn't go through the game's online play.

**New to this?** Follow the steps below in order, or [let an AI assistant walk you through it](#set-it-up-with-an-ai-assistant).

---

## Will it work on my headset?

**This is not a standalone Quest app.** The game runs on your PC, and your headset works as the PC's screen. You need:

- **A gaming PC** that runs Sparking! ZERO well. VR is harder on a PC than a flat screen, so more power helps.
- **The game on Steam.** That's the version this is tested on. Other versions (like Game Pass) aren't tested.
- **A VR headset connected to that PC.**

| Headset | Works? |
| --- | --- |
| Quest 3 | Yes, tested with Virtual Desktop |
| Quest 3S, Quest 2, Quest Pro | Yes, connected to your PC the same way as a Quest 3 |
| Valve Index, Pico, Vive and other PC VR headsets | Should work, not tested |
| Any headset on its own, without a PC | No |

**Connecting a Quest to your PC:** this guide uses **Virtual Desktop** (a paid app on the Quest store), which is what the mod is tested with. Air Link, a Link cable and Steam Link should work too, but they aren't tested.

---

## Install it with the launcher

The launcher is one small program. It installs the mod, keeps it up to date and starts the game in VR, so you need nothing else.

1. Download **`Sparking-ZERO-VR.exe`** from the [Releases](../../releases) page.
2. Open it. **Windows may say "Windows protected your PC"**, with an **unknown publisher**. That means the file isn't signed by a company Windows knows: a signature costs money every year, and this is a free mod. Check that you got the file from this page, then press **More info** and **Run anyway**.
3. Press **Install**. It gets the mod from this page and UEVR, the program that puts the game in VR, from its maker's page. The launcher is in your Start menu from then on.

> **Get the launcher from this page only**, `github.com/pillowforge/SparkingZeroVR`. Never open one somebody sends you in a chat, even a friend: a fake one would look just like it.

> **Does your antivirus block it?** Antivirus programs can take a new program with no signature for a bad one. Leave your antivirus on, and [install the zip by hand](#install-it-by-hand-instead) instead.

**Already have the mod?** Press **Install** in the launcher all the same. Your settings and arm measurements are kept.

## Play (every time)

1. **Connect your headset to your PC** (start Virtual Desktop and connect), with the game closed.
2. **Open the launcher and press Play in VR**, then leave the mouse and keyboard alone until you see the game in your headset.
3. **If a menu floats in front of you,** that's UEVR's menu, and your controllers won't reach the game while it's open. **Close it by pressing both thumbsticks in at the same time.** Press them in again to open it any time.
4. **Start a match:** any offline mode works. Training is an easy place to start: Battle & Training → Super Training → Training. Pick any character. Goku (Super) is the most polished.
5. **Stand or sit how you'll play, look straight ahead, and recenter:** open UEVR's menu (both sticks in), go to **VR → Runtime**, press **Recenter Horizon**, then **Set Standing Origin**, and close the menu.
6. **First time only, measure your arms** so your in-game arms match yours: open UEVR's menu, go to **LuaLoader → Script UI**, and press **Measure my arms**, in the position you play in.

**Updating:** the launcher says when there's a new version. Press **Update**.

**Removing it:** press **Help**, then **Remove the Mod**. The game and your saves stay. If you had the mod's zip installed by hand before the launcher, that older copy comes back: delete its folder, `%APPDATA%\UnrealVRMod\SparkingZERO-Win64-Shipping`, to be rid of it too.

---

## Controls

The buttons are the game's own Xbox controls, mapped onto your controllers.

![Touch controller diagram](images/controllers.svg)

| Your controller | What it does |
| --- | --- |
| Left **stick** | Move |
| Right **B** | Rush attack (punches and kicks). Hold it for a smash |
| Left **Y** | Ki blast. Hold it for a bigger one |
| Right **A** | Dash. Hold it to go farther |
| Left **X** | Super Perception |
| Right **grip** | Guard |
| Left **grip** | Jump, and hold it to fly up |
| Left **trigger** | Fly down |
| Right **trigger** (hold) | Charge ki. Keep holding it until Sparking! starts |
| Right **trigger** (hold) + right **B**, or + left **Y** | First super move, or the second |
| Right **trigger** (hold) + left **X**, in Sparking! | Ultimate |
| Right **trigger** (hold) + right thumb on the **thumbrest** + left **stick** up, or right | Skills |
| Right **stick** pressed in, while you're being hit | Break out of a rush, for some of your skill stock |
| Right **grip** + right **B**, up close | Throw |
| Right **stick up** | Transform (below) |
| Both **sticks** pressed in | Open or close UEVR's menu |

**Transforming:** push the right stick up and hold it, and a ring of your character's forms appears. Point your right hand at a form and let go of the stick to transform into it. A quick flick up instead climbs one form.

**All of this in your headset:** open **Controls** on the settings ring (below) for these buttons on a drawing of your controllers. The right trigger turns the page to the gestures, and right B closes it.

**Changing settings mid-fight:** the gear at the bottom of that ring opens the settings ring in its place: point at the gear and let go. It stays open, with the stick let go. Every setting is in there, in groups: Comfort, Sizing, Fighting, Picture and Sound. Point at a group and pull the right trigger to go into it. Then point at a setting and its choices come out beside it, then point at one and pull the right trigger. Change as many as you like, then press right B to close it. One that's greyed out has nothing to change right now. The trigger on the middle takes you back: to the groups, then to your forms. A hit you take closes it. While it's open, the right trigger and right B do nothing in the fight. Every setting is in Script UI too.

---

## The mod's settings

Open UEVR's menu (both thumbsticks in) and go to **LuaLoader → Script UI**. Everything saves by itself.

- **Motion Controls:** punch, throw ki blasts and fire super moves with your hands, standing up. On to begin with; your buttons keep working either way. See [Gestures](#gestures-new-and-optional) below.
- **Ki Blast Aim:** how a ki blast you throw with your hand flies. **Straight** is the default; **Follow Hand** curves it the way you throw. Ki blasts on left Y stay the game's own, so it's greyed out with Motion Controls off.
- **View Height:** moves your eyes, and your hands with them, a little down (**Lower**) or up (**Higher**, **Highest**), about 5 cm a step. **Normal**, your character's own eyes, is the default. Recenter first, sitting or standing as you play ([Play](#play-every-time), step 5): that alone puts your eyes at your character's, however tall you are.
- **Turning:** **Snap** turns in steps (more comfortable for most people), **Smooth** turns continuously, both with the right stick. **Real** turns your character when you turn yourself, standing or in a swivel chair: your body and the left stick follow where you face, the right stick turns nothing, and the view only turns by itself to put the opponent in front of you when they vanish behind you.
- **Smooth Turn Speed:** how fast **Smooth** turns you: **Slow**, **Normal** (the default) or **Fast**. It does nothing with Turning on Snap or Real, so it's greyed out then.
- **Performance:** opens to two settings for a higher frame rate.
  - **DLSS:** for NVIDIA RTX graphics cards only. **Off** is the default. **DLAA** is the sharpest, **Performance** the fastest. Try **Quality** first.
  - **Graphics Mode:** for any graphics card. **Quality**, the default, is the game's own look. **Performance** takes small touches out of the picture and runs the fastest, and **Balanced** is in between. If you miss something at Performance, try Balanced.
- **Measure my arms:** matches your in-game arms to your real ones. Do it once, in the position you play in.
- **Dragon Fist view:** Super Saiyan 4 Goku's Dragon Fist. **On its back** rides the golden dragon while it flies; **Off** keeps first person.
- **Character Voice:** on by default. Turn it off and your character stays silent, so you can shout the lines yourself; the opponent still talks. To mute every voice, turn the game's own **Voice Volume** down to 0 (the game's Options → Sound).
- **Opponent Distance:** how close the opponent looks when they're right up to you. **Close**, the default, is the game's own distance and **Far** 2.5 m. Only what you see changes, so at Far punches can stop a bit short of them, theirs and yours, and still hit.
- **Opponent Size** and **Your Size** (Big mode): draw the opponent, you or both bigger, for the spectacle. **Normal** is the default; **Big** is 10 times the size, **Huge** 30 (you 20), **Colossal** 120 (you 45). A big opponent moves slower the bigger they are, but goes down and gets back up from a hit in a few seconds; a big you keeps your own speed, your eyes up at your head.
  Linked versus plays both at Normal, and greys them out.
- **Microphone:** off by default. On, your friend hears you in linked versus, through their game, and they see your character's mouth move as you talk. The mod listens to your microphone only from a linked fight's start until you leave it, through a pause and the wait for a rematch. Your voice goes locked, so only your friend's PC can play it, and nobody's voice is saved.
- **Friend's Voice:** how loud you hear your friend in linked versus, whether your own Microphone is on or not: **Off**, **Quiet**, **Normal** (the default) or **Loud**. It comes from where their character is, quieter from farther away but never too quiet to follow, and goes with the game's own volume in Windows' volume mixer.
- **Which microphone:** picked in the launcher alone: **Settings**, then **Which One** beside Microphone. **Automatic** takes Virtual Desktop's, else the one Windows uses; or pick yours, and talk: a bar moves if it hears you. The launcher listens only while that bar is on your screen, and keeps and sends nothing. One that isn't plugged in stays your pick, and Automatic is used until it is back.

Apart from riding the dragon, the view stays first person throughout, ultimates, transformations and rush finishers included.

**Stop the mod:** turns the VR mod off and puts the game back as it was. **Start it again**, then at the top of the menu, turns it back on.

---

## Linked versus: you and a friend (new)

Fight a friend, each in VR on your own PC, each as the fighter you pick. It doesn't use the game's online play, and nothing goes to Bandai Namco.

You start it from the mod's [launcher](#install-it-with-the-launcher) on both PCs. You both need the same version of the mod and of the game: the launcher says so when they differ.

**Your friend can't see your home internet address.** What your two PCs say to each other goes through a small program online that stands between them. Cloudflare, the company that runs it, can see both addresses and when you play, and so could the mod's maker. No name ever goes through it, and your voices only locked, so nobody but the two of you can hear them.

**The first time, one paste each:**

1. One of you presses **Friend**, then **Invite a Friend**, and sends the message with the friend code. It's safe to send anywhere.
2. The other gets the launcher from this page, presses **I Have a Friend Code**, pastes the message in and sends back the reply it shows.
3. The first one pastes the reply. Paste only the one your friend sent you themselves. You're connected, and both PCs remember it.

**To play:**

1. With the game closed, both press **Friend** in the launcher, then **Pick Fighters**. Pick who you want to fight as, and press **Ready**. Player 1 picks the stage too.
2. Once you're both ready, either of you presses **Start Fight**, and the game starts for you both. Put your headset on and leave the controllers alone: the fight comes up by itself, in a minute or two.
3. Fight. To play the same battle again, both press **Rematch** on the settings ring (right stick up, then the gear, then **Linked Versus**).

**Change Character**, next to **Rematch**, is for other fighters, in the middle of a fight or after it. Either of you picks it, the fight ends for you both, and the game waits while you both pick again in the launcher, press **Ready** and start the fight.

**Stop**, next to it, ends the fight and closes the game. Your settings are as they were, and the launcher is there for the next one.

- **Linked versus frame rate:** 60 or 72, in the mod's menu, and you both need the same. Pick 60 if either PC struggles: the fight runs at the slower PC's speed for you both.
- **Ki Blast Aim and both sizes** rest while you fight a friend, and come back after.
- **You never connect?** Press **Friend** in both launchers: it says what's wrong. If Windows asks whether the launcher or the game may use the network, allow it.
- **"Today's free fights are used up":** the small program online only does so much a day, for everyone together, and starts again at midnight UTC. Until then the launcher offers a direct connection, once both of you say yes. Then your friend can find out your home internet address, so do it only with someone you know and trust. Some home routers and networks, such as a phone's, never let two PCs connect directly: then only waiting helps. This is new, and only proven between two homes so far.
- **"Different versions":** update the game in Steam, and press **Update** in the launcher, on both PCs.

---

## Common questions

**What game is this?**
[DRAGON BALL Sparking! ZERO](https://store.steampowered.com/app/1790600/), Bandai Namco's Dragon Ball fighting game. This mod isn't a separate game: you need to own Sparking! ZERO on Steam, and the mod puts it in VR.

**Is this on the Quest store? Does it run on the Quest by itself?**
No. It's a PC mod: the game runs on your PC and your Quest shows it, connected with Virtual Desktop. See [Will it work on my headset?](#will-it-work-on-my-headset)

**Will it work on my Quest 3S / Quest 2 / Quest Pro?**
Yes, connected to a gaming PC, the same way as a Quest 3.

**Do I need a gaming PC?**
Yes. The PC does all the work, so it needs to run Sparking! ZERO well.

**Is it free?**
The mod is free. You need the game on Steam, and Virtual Desktop is a paid app on the Quest store.

**Can I play it online?**
No. It switches itself off outside offline modes, because mods online can get you banned.
To fight a friend, use [Linked versus](#linked-versus-you-and-a-friend-new), which doesn't go through the game's online play.

**Can I play seated?**
Yes. Everything works on the buttons.

## Something's not right?

**My controllers do nothing in the game.**
UEVR's menu is open. Press both thumbsticks in to close it.

**My view is off to one side, or I'm too tall or short.**
Look straight ahead and recenter: UEVR's menu → VR → Runtime → Recenter Horizon, then Set Standing Origin.

**My arms are the wrong length, or my hands don't line up.**
UEVR's menu → LuaLoader → Script UI → Measure my arms, in the position you play in.

**The game starts flat, not in VR.**
Check that your headset was connected before you pressed **Play in VR**. The launcher says what went wrong and what to do. If you installed the zip by hand, check that Easy Injector is on OpenXR naming Virtual Desktop. If it still won't go into VR, try [plain UEVR](#prefer-plain-uevr) instead.

**Easy Injector says the UEVR backend "might not be compatible".**
The mod is tested on UEVR nightly 01143, and your Easy Injector has a different version. It may still work. If it doesn't, use [plain UEVR](#prefer-plain-uevr).

**Something else went wrong.**
Ask on the [Discussions](../../discussions) page. Say what you were doing and attach the file the launcher makes: **Help**, then **Pack the Logs**. It takes out names and internet addresses. Without the launcher, attach the newest log from `%APPDATA%\UnrealVRMod\SparkingZERO-Win64-Shipping\data\logs` (paste that into File Explorer's address bar).

---

## Gestures (new and optional)

Gestures let you make some moves with your real hands instead of a button. They're new, and your buttons keep working either way, so you can ignore this section and play normally.

They're on to begin with: the first of the mod's settings (UEVR's menu → **LuaLoader → Script UI**), **Motion Controls**, turns them all off or on. Make gestures standing up.

- **Punch:** punch forward with either hand, fist closed, for a rush attack.
- **Ki blast:** push your hand forward, wrist tipped up and palm toward the opponent, to fire a ki blast from it.
- **Power up:** snap both hands down to your sides and hold them there to charge ki.
- **Guard:** cross your wrists in front of your face and hold them there to guard. Your arms stay where you hold them, fists closed.
- **Ki super moves:** make your character's shape for the move. Every Kamehameha is both hands cupped at your hip, held to charge where the move charges, and it fires as you thrust forward. A Spirit Bomb is both hands over your head, Special Beam Cannon a hand at your forehead (it fires as you thrust that arm out), a Masenko both hands at your forehead, palms forward, and a Final Flash both arms spread wide to your sides. Other moves have simple shapes of their own, and an Ultimate's shape starts it only in Sparking!. Characters are getting them one at a time, and melee super moves stay on their buttons.
- **Transform:** cross your forearms in front of your chest or face, then sweep both hands down to your sides to go up one form, as a flick of the right stick does (from the top form, back to base). One buzz as it transforms; two short buzzes mean you can't yet, for want of skill stock or another form.

**Not sure how a gesture goes? Do it the way you'd naturally do it.**

---

## Set it up with an AI assistant

Copy this whole message into any AI chat (ChatGPT, Claude, Gemini...) and it will walk you through the setup one step at a time, and help if you get stuck.

```text
Please walk me through installing and playing the Sparking! ZERO VR mod, one step at a time. Wait for me to say "done" before giving the next step. Start by asking me which headset I have and how I connect it to my PC, and adjust the steps to my answers. If something goes wrong, help me fix it before moving on. Use only the facts below; if I ask something they don't cover, say so rather than guessing.

FACTS ABOUT THE MOD
- It's a free VR mod for DRAGON BALL Sparking! ZERO on PC. It is not a standalone Quest app: the game runs on a gaming PC and the headset is the PC's screen.
- Needs: a gaming PC, the game on Steam (other versions aren't tested), and a PC VR headset. Quest 3 with Virtual Desktop is tested. Quest 3S, Quest 2 and Quest Pro work connected to the PC the same way. Air Link, a Link cable, Steam Link and other PC VR headsets should work but aren't tested.
- Never in the game's online modes: the mod switches itself off there, because mods online can get you banned.
- To fight a friend, use linked versus, described below, which doesn't use the game's online play.
- Download: the launcher, Sparking-ZERO-VR.exe, from https://github.com/pillowforge/SparkingZeroVR/releases and nowhere else, never from a chat: a fake one would look the same. It installs, updates and starts the mod, and gets UEVR (nightly 01143) from its maker's page by itself.

INSTALL (ONCE)
1. Download Sparking-ZERO-VR.exe from the Releases page and open it. Windows may say "Windows protected your PC" with an unknown publisher, because the file has no paid signature: check it came from that page, then More info, Run anyway.
2. Press Install. Someone who had the mod before presses Install too; settings and arm measurements are kept.
If an antivirus blocks the launcher, leave the antivirus on and install by hand instead (below).

PLAY (EVERY TIME)
1. Connect the headset to the PC (for Quest: start Virtual Desktop and connect), with the game closed.
2. Open the launcher (it's in the Start menu), press Play in VR, and leave the mouse and keyboard alone until the game shows in the headset.
3. If a UEVR menu floats in view, the controllers don't reach the game while it's open. Press both thumbsticks in together to close it (and again to open it).
4. Start a match in any offline mode. Training is an easy place to start: Battle & Training, then Super Training, then Training. Goku (Super) is the most polished character to start with.
5. Look straight ahead and recenter: UEVR menu, VR, Runtime, Recenter Horizon, then Set Standing Origin.
6. First time only: UEVR menu, LuaLoader, Script UI, Measure my arms, in the position you play in.
The launcher says when there is an update. Help, Remove the Mod takes it away.

BY HAND INSTEAD
The mod is SparkingZERO-Win64-Shipping.zip from the same Releases page, extracted to %APPDATA%\UnrealVRMod\SparkingZERO-Win64-Shipping (exactly that name; make UnrealVRMod if it isn't there; when updating, replace the files). The game is then started with Unreal VR Easy Injector, the setup program from https://github.com/oduis/UEVRDeluxe/releases: click DRAGON BALL: Sparking! ZERO in its list, choose "OpenXR, linking via:" with the headset's connection named, and press the start button. Antivirus may flag the injector; it joins itself to the game, which looks suspicious.

CONTROLS (TOUCH CONTROLLERS)
Left stick move. Right B rush attack, held for a smash. Left Y ki blast, held for a bigger one. Right A dash, held to go farther. Left X Super Perception. Right grip guard. Left grip jump, and fly up. Left trigger fly down. Right trigger (hold) charge ki, held until Sparking! starts. Right trigger held and right B: first super move; and left Y: second super move; and left X, in Sparking!: Ultimate. Right trigger held, right thumb on the thumbrest and left stick up or right: skills. Right stick pressed in while being hit: break out of a rush. Right grip and right B up close: throw. Right stick up: transform (hold it for a ring of forms and point at one, or flick it to climb one form). The gear at the ring's bottom opens the settings ring: Motion Controls, Ki Blast Aim, Turning, Opponent Distance, Opponent Size and Your Size. Point and pull the right trigger to change one; right B closes it. Controls on that ring shows all these buttons on a drawing of the controllers, and the gestures.

THE MOD'S SETTINGS (UEVR MENU, LUALOADER, SCRIPT UI)
Motion Controls: hand motions for moves, made standing, on to begin with. Ki Blast Aim: thrown ki blasts fly Straight, or Follow Hand to curve the way you throw. View Height: your eyes a little Lower, Higher or Highest; recenter first, sitting or standing as you play. Turning: Snap or Smooth with the right stick, or Real to turn your character by turning yourself. Smooth Turn Speed: Slow, Normal or Fast, for Smooth only. Performance: open it for DLSS, for NVIDIA RTX cards only (try Quality), and Graphics Mode, for any card: Quality (the game's own look, to begin with), or Balanced or Performance, which take small touches out of the picture for a higher frame rate. Measure my arms. Dragon Fist view: ride Super Saiyan 4 Goku's dragon on its back, or Off. Character Voice: off keeps your character silent so you can say the lines yourself, the opponent still talking; the game's own Voice Volume (Options, Sound) at 0 mutes every voice. Opponent Distance: how close the opponent looks up close, Close (the game's own, to begin with) or Far (2.5 m). Opponent Size and Your Size (Big mode): Normal, Big (10 times), Huge (30, you 20) or Colossal (120, you 45), a big opponent slower. Apart from the dragon, the view is first person throughout. Stop the mod: turns the VR mod off; Start it again turns it back on.

LINKED VERSUS (FIGHTING A FRIEND, EACH IN VR ON THEIR OWN PC)
Each player as the fighter they pick, through a small program online between the two PCs, not the game's online play; neither sees the other's home internet address. It starts from the mod's launcher on both PCs, with the same version of the mod and of the game. Once, one paste each: Friend, then one presses Invite a Friend and sends the message, the other presses I Have a Friend Code, pastes it and sends back the reply it shows, and the first pastes that. To play, with the game closed: both press Friend, Pick Fighters, pick, and press Ready; then either presses Start Fight, the game starts for both, and both leave the controllers alone until the fight starts. Rematch, on the settings ring under Linked Versus, plays it again once both press it. Both must pick the same Linked versus frame rate, 60 or 72, in the mod's menu. Change Character, beside it, ends the fight for both and the game waits while both pick again in the launcher. Stop ends the fight and closes the game, the settings as they were. Ki Blast Aim, Opponent Size and Your Size rest in it. Your friend's real arms and head show on their character, and yours on theirs; Microphone, off to begin with, has your friend hear you through their game and see your character's mouth move as you talk: it listens only from the fight's start until you leave it, and your voice goes locked, for your friend's PC alone. Friend's Voice is how loud you hear them. If it never connects: press Friend in both launchers, which says what's wrong, and allow the launcher and the game on the network if Windows asks. When today's free fights are used up, a direct connection needs both to say yes, shows each the other's internet address, and some routers never allow it.

FIXES
Controllers do nothing: the UEVR menu is open; press both sticks in. View off to one side: recenter. Arms the wrong length: Measure my arms. Game starts flat: the headset must be connected before pressing Play in VR; the launcher says what went wrong. By hand, Easy Injector must be on OpenXR naming the right connection. Easy Injector warns the UEVR backend "might not be compatible": the mod is tested on UEVR nightly 01143; it may still work, and plain UEVR nightly 01143 is the fallback (get it from https://github.com/praydog/UEVR-nightly/releases, run UEVRInjector.exe, use Import Config with the mod's zip, answer Yes to the DLL warning, start the game, pick it in the list, choose OpenXR, press Inject). Anything else: ask on https://github.com/pillowforge/SparkingZeroVR/discussions with the file from the launcher's Help, Pack the Logs, or by hand the newest log from %APPDATA%\UnrealVRMod\SparkingZERO-Win64-Shipping\data\logs.
```

---

## Install it by hand instead

The other way, without the launcher: the mod's zip, and another program that starts the game in VR.

### What you need to download

1. **The mod:** `SparkingZERO-Win64-Shipping.zip` from the [Releases](../../releases) page.
2. **Unreal VR Easy Injector**, the app that puts the game in VR: the setup program from [its Releases page](https://github.com/oduis/UEVRDeluxe/releases) ([website](https://uevrdeluxe.org/)). Install it.

> Your antivirus may warn about the injector. That's expected: it works by joining itself to the game while it runs, which looks suspicious to antivirus software. Add an exception if it blocks it.

### Install the mod (once)

1. Open **File Explorer**, click its address bar, paste `%APPDATA%\UnrealVRMod` and press **Enter**. If Windows says the folder doesn't exist, open `%APPDATA%` the same way and make a new folder in it called `UnrealVRMod`.
2. **Right-click the mod's zip** and choose **Extract All…**
3. Set the folder it extracts to as `%APPDATA%\UnrealVRMod\SparkingZERO-Win64-Shipping`, exactly that name, and press **Extract**. Updating from an older version? Choose **Replace the files** when Windows asks. Your settings are kept.

That folder is the game's UEVR profile. Easy Injector and plain UEVR both read it.

### Play (every time)

1. **Put your headset on and connect it to your PC** (start Virtual Desktop and connect).
2. **Open Unreal VR Easy Injector on the PC** and click **DRAGON BALL: Sparking! ZERO** in its game list. If it isn't there, press **Rescan game library**.
3. **Choose OpenXR:** pick **OpenXR, linking via:** and check that it names Virtual Desktop. Click the name to change it.
4. **Press the start button at the bottom.** It starts the game and puts it in VR after a short wait.
5. Carry on from step 3 of [Play](#play-every-time) above.

---

## Prefer plain UEVR?

1. Get UEVR nightly 01143: on [praydog/UEVR-nightly releases](https://github.com/praydog/UEVR-nightly/releases), find "UEVR Nightly 01143", download `uevr.zip`, unzip it and run `UEVRInjector.exe`.
2. Click **Import Config** on the left and pick the mod's zip, still zipped, with its name unchanged. Answer **Yes** to the DLL warning: the DLLs are the mod's plugin and NVIDIA's DLSS. (This does the same as **Install the mod** above, so you only need one of the two.)
3. Start the game, pick it in the list at the top (if it isn't there, close UEVR and open it again), choose **OpenXR**, and press **Inject**.
4. Carry on from step 3 of [Play](#play-every-time) above.

---

## Credits

- NVIDIA DLSS: the release ships NVIDIA's `nvngx_dlss.dll` (DLSS 310.9.16), unchanged, under NVIDIA's terms (`NVIDIA-DLSS-LICENSE.txt` in the zip). NVIDIA and DLSS are trademarks of NVIDIA Corporation.
- UEVR by praydog: the mod's plugin is built against UEVR's plugin API (MIT).
- Unreal VR Easy Injector by oduis.
- Opus, by Xiph.Org, Skype Limited and others: the codec of the players' voices in linked versus, in the mod's plugin, unchanged. From [opus-codec.org](https://opus-codec.org), under its BSD license (`OPUS-LICENSE.txt` in the zip).
- Anime4K by bloc97: its upscaler, in the mod's plugin, sharpens the form pictures on the right-stick menu. From [Anime4K](https://github.com/bloc97/Anime4K), under the MIT License (see `LICENSE` in the zip).
- Icons on the right-stick menu, made by Lorc (Motion Controls, Ki Blast Aim, Turning, Settings) and Delapouite (Opponent Distance, Opponent Size, Your Size): from [Game Icons](https://game-icons.net), under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). The shapes are unchanged, recoloured with a dark edge added.
- The Back arrow, made by Colton Wiscombe, and the Controls icon, made by Austin Andrews: from [Material Design Icons](https://pictogrammers.com) by Pictogrammers, under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Recoloured the same way.

## Disclaimer

Sparking! ZERO VR is an unofficial fan mod. It is not affiliated with, endorsed by or sponsored by Bandai Namco Entertainment, Toei Animation, Bird Studio/Shueisha or NVIDIA. DRAGON BALL and DRAGON BALL Sparking! ZERO belong to their owners. The code is MIT licensed (see `LICENSE`).
