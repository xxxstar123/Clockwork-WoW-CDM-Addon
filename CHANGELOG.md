# Changelog

## 4.7.0 – A buff picker that lists buffs

- Fixed: The buff picker lists only buffs, and the spell picker only spells.
- Fixed: A buff is no longer hidden behind a spell with the same name.
- Fixed: Stacks (Bar) no longer sits full: it fills to the spell's own stack cap, and the fill eases up smoothly.
- Fixed: WoW Forever: groups no longer jump when you change form.
- Other: A buff nothing knows yet is no longer listed from your spellbook - add it with Add ID; Clockwork remembers it once it lands on you.
- Other: Two buffs with the same name share one row (the other one: Add ID).
- Other: "Max stacks" is gone from Stacks (Bar); the spell's own cap is used.
- Other: Lighter when you change form.
- /reload is enough

## 4.6.0 – The GCD swipe stays, and quieter form swaps

- Fixed: the global cooldown swipe no longer stops showing after the first pause between casts.
- Lighter when you change form and on loading screens.
- /reload is enough

## 4.5.0 – Stacks as a bar, and a quieter combat edge

- New: **Stacks (Bar)** - one bar filled by the stacks of a buff or debuff, out of their maximum, instead of one pip per stack. The maximum is the spell's own stack cap; your own "Max stacks" wins when you set it, and 0 hands the bar back to the spell's own cap.
- Fixed: an addon error during an update could leave part of your design, or all of it, no longer refreshing until something else woke it.
- The old "Stacks" element is now called **Stacks (Pips)**. Only its name changed - your saved layouts and settings are untouched.
- Lighter in combat: aura ticks that only refresh auras you already have no longer re-run the layout, and the start and end of a fight are spread over a few frames instead of one heavy frame.
- /reload is enough

## 4.4.0 – Buffs from talents you didn't take

- Fixed: aura icons and bars now show a buff whenever it is on you, even when it comes from a talent you did not take (for example Ascendance from Deeply Rooted Elements, Tree of Life from Reforestation, Avenging Wrath from Radiant Glory). They look, sound and collapse like any other aura.
- Fixed (Retail): after a /reload inside a dungeon or Mythic+ key, aura icons and bars no longer leave an empty gap in their row for the rest of the key.
- Lighter in combat: totem changes, buff changes and key presses do less work, and the layout no longer re-checks itself twice when nothing moved.
- /reload is enough

## 4.3.0 – Ping a spell straight from its icon

- New: hover an icon and press your ping key to ping that spell or item to your group. Tooltips must be on.
- Fixed: the "When none left" look now shows up while a shared item cooldown is running, so a potion you have run out of finally looks empty.
- Form swaps are smoother and cheaper: shapeshifting through no form now paints once instead of twice. Dropping back to no form shows its icons a quarter second later.
- /reload is enough

## 4.2.0 – Smoother pulls and form changes

- Starting a fight is smoother: the cosmetic half of the first pass is painted one pass later, so the pull itself stays light.
- Item icons skip a repaint when their own cooldown did not move.
- A form change re-reads only what the form can move and lays out only the groups that moved.
- /reload is enough

## 4.1.0 – A target change costs less

- Changing target now re-reads only what actually reads the target and moves only the groups that moved, instead of redoing the whole screen.
- A new target drops range answers for spells it no longer tracks.
- Learning a spell, changing stance or swapping an overridden spell no longer force a full redraw.
- /reload is enough

## 4.0.0

- New Widgets/Misc tool
- Two fixes
- CPU/code cleanup pass (no player-visible change)
- /reload is enough

## 3.9.0 – Keybinds that follow your modifiers

**New**
- **Keybind text follows modifier macros:** an icon shows the key that casts its spell right now. Hold Shift, Ctrl or Alt and the text changes at once; let go and it changes back. Works for macros with [mod:...], and for items and equipment slots too.
- **Cast bar pushback:** when a hit delays your cast by 0.5 s or more, the cast bar's time shows it, e.g. `1.4 +0.8`.

**Fixed**
- "Fade everything while mounted" no longer keeps everything faded once you are in combat, and now fades and comes back the moment you mount or dismount.
- Cast bar text: the timer of a previous cast could keep overwriting the current one.

**Other**
- Lighter in combat with long sequence macros: their text is read once, not on every keybind update.

/reload is enough.

## 3.8.0 – Threshold steps on a bar

**New**
- **Three threshold steps** on a bar with their own colours and tick lines, each line sitting at its step's limit. Over the top step the fill keeps that step's colour.
- A threshold list shorter than three rows shows and paints the missing steps.

**Fixed**
- Charge counts: a charge event only re-reads spells that actually have a count, so counts stop flickering.

Profiles you exported before this version pick the steps up on import.

/reload is enough.

## 3.7.0 – Lengths that stay put

**Fixed**
- An Auto size bar keeps the Length you typed, a hidden bar holds its own, and a row of bars shares the longest one.
- An idle cast bar with "Keep its place while hidden" off no longer swings its column wider and back on every cast.
- In design mode, aura items count toward a group's size, so an Auto size bar previews the block around it. Play is unchanged.

**Changed**
- The Length box is never greyed out now. With Auto size on it used to lock when the bar was fitted to its group, which left some bars with no dial at all. A Length you type always counts: the bar takes the larger of its group's length and your own.

**Please check**
- Lengths you never typed no longer stretch a group. If a bar looked wider than you set it (a power bar jumping to 240 after Detach, Create or deleting its preset), it now stays at the size you chose. Designs you imported from an older version are left exactly as they were.

**Other**
- Cheaper in a fight: fewer full settle passes, and bars follow your own auras again after a target swap.

/reload is enough.

Recent versions of Clockwork.

## 3.6.2 – Auto size is per bar

**Fixed**
- **Auto size is a setting of the bar, not of the preset:** turning it off on one bar no longer changes its neighbours, and a bar with it off sizes only itself.
- The cast bar keeps the Length you typed; the fitted length is kept apart from it.
- A stale fitted length can be cleared and never leaks into a preset.
- Bars that were shown but never counted as running are handled.

Includes the frozen-bar fix: a bar's fill and ticks no longer stop while the timer runs.

/reload is enough.

## 3.4.0 – The one pixel gap

**Fixed**
- A group anchored to another no longer sits one pixel out: the gap now lands on an even pixel, in rows and in columns alike.

/reload is enough.

## 3.3.0 – Tidier edges and readouts

**Fixed**
- The cast bar spark is always a crisp two pixels wide.
- Scale readouts show whole percents where the step allows it.

**Other**
- A pile of unused internals removed; nothing you see changes.

Existing designs and settings are unchanged. /reload is enough.

## 3.2.0 – Auto size bars match what you see

**Fixed**
- In design mode an Auto size bar now fits the row as it is drawn there, so what you set up is what you play with.
- A group hanging off another no longer leaves a ragged end on side bars.
- Scale reads as a whole percent on icons; other elements still keep the exact number you type.
- The cast bar's latency zone stays inside the bar art.

/reload is enough.

## 3.1.0 – Power elements follow Scale

Highlights:

- Scale works on power elements: the bar, the combo strip, the pip spacing and the texts all follow it, with a Scale row in the designer.

Your existing power elements keep the size they have now.

/reload is enough.

## 3.0.0

Highlights:

- A colour per pip: stacks, power pips and the combo strip can carry a colour for each slot; leave one unset and it keeps the bar's colour.
- Minimap button to open the designer.
- Power bar ticks can repeat at every multiple of a spell's cost, with the tick showing either a value or a spell.
- Thresholds on power bars keep their colour in a fight.

Fixes:

- The Center rows are greyed out when the group is already centred that way.
- Power cards in the designer get their full width.

Existing designs and settings are unchanged. /reload is enough.

## 2.9.0

Fixes:

- Icon and bar borders no longer look one line thicker on one side; they sit the same at nearly every screen size and interface scale.
- Side rows that nothing sizes are no longer laid out twice each pass.
- Text that already shows is not written again.

Existing designs and settings are unchanged. /reload is enough.

## 2.8.0

Highlights:

- Pick how a cooldown sweeps, per icon: the classic round sweep or a bar that drains from the bottom. Rounded icon corners stay clean while the sweep runs.

Fixes:

- Icons you detach from a preset now stay detached after a reload or when you change their item or slot.
- Fixed Lua errors in groups showing Blizzard aura buttons on retail.

Existing designs and settings are unchanged.

## 2.7.0

Highlights:

- Aura icons now get a coloured border that shows the debuff type — Magic, Curse, Disease, Poison — using the game's own colours. It applies to debuffs on you and to your debuffs on your target, and it works both in and out of combat. Always on, nothing to set up.

Fixes:

- The coloured border now follows the rounded corners of the icon instead of showing square edges, also on rows that wrap to a second line and on icons that are not auras.

Existing designs and settings are unchanged. /reload is enough.

## 2.6.0

Highlights:

- Scale is now a percent: group, bar and icon Scale show and take 50 % to 200 % in steps of 5, with the exact value in the box (for example 92 %). You can type an exact number, and the arrows stop at the nearest end.

Existing designs and settings are unchanged. /reload is enough.

## 2.5.0

Fixes:

- Design mode: if you typed a new Spell ID into an icon and then clicked a different element without pressing Enter, the window could jump back to the icon you left. It now stays on the element you clicked, and the Spell ID you typed is still saved.

Existing designs and settings are unchanged. /reload is enough.

## 2.4.0

Fixes:

- The element window now closes when you leave design mode (Done, Escape, or entering combat).
- The window follows a spec change and stays on the right element. After an undo or an import it re-opens on the live element instead of an old copy.
- Number boxes: only Enter saves what you type. Clicking away or pressing Escape drops it. The arrows, the mouse wheel and the slider thumb end typing first, the way Blizzard's spinners do.
- A box you are typing in is never overwritten by something happening behind it.
- Window titles capitalise after a dash too, for example "Off-Hand". A spell the game has not cached yet shows "Spell <id>" instead of just "Spell".
- Adding an element with "+" and picking its spell now selects that element and opens its window.

Existing designs and settings are unchanged. /reload is enough.

## 2.3.0

Highlights:

- Element windows now show in the title which element you are editing, for example "Cast Bar: You" or "Swing Timer: Main Hand".
- The "+" button picks the new element and opens its window right away.

Fixes:

- In the element window a typed number is saved when you press Enter. The arrows, the mouse wheel and the slider work as before, and a box you are typing in is no longer overwritten.
- Changing spec keeps the window on the right element, or closes it if that element is gone.

Existing designs and settings are unchanged. /reload is enough.

## 2.2.0

Design Mode look:

- The selected and hovered outline now matches Blizzard's Edit Mode blue.
- The role icon buttons are round again, and the buttons in the control strip are evenly spaced.
- The move handle no longer overlaps the outline of the element it belongs to.
- A free group's "+" button no longer sits on top of the parent group's side "+".

/reload is enough.

## 2.1.0

- Glows on icons are now the right size (they were drawn about 10% too small on square icons).

## 2.0.0

**Quit WoW and start it again once after updating** (this version adds and removes files; /reload is not enough).

- One new layout engine replaces the two old collapse engines: layouts collapse the same way in and out of combat.
- Auras now close gaps cleanly in combat too: rows and columns follow your buffs with no holes.
- Side bars keep their own saved length instead of stretching to the column next to them.
- Removed the layout import from other addons - it caused problems with layouts.

## 1.9.0

**Fixed**
- Cast bars with Auto width no longer come up at the wrong length in a fight. Open Design Mode once on
  your layout: the cast bar then remembers the width of its group as its own Width, so it is the same
  before the pull, during the fight and after. Other bars keep the length you gave them.
- Buff stack numbers that the game still shares in combat show again (for example Maelstrom Weapon on
  pips, aura bars and aura icons). On aura bars and aura icons, stacks show from 2, like Blizzard's own
  buffs.

**Other**
- Clockwork no longer tells you to add spells to the Cooldown Manager: the in-combat chat tip and the
  note in the element window are gone.

/reload is enough.

## 1.8.34

Every change below is for Retail and WoW Forever. **Quit WoW and start it again once after updating** (this version adds a new file).

### ✨ Highlights - what's new

**📌 Dummy anchor - attach other addons to a Clockwork group**
- Design mode > a group's page > tick **Dummy anchor**. Clockwork puts an invisible frame called `ClockworkAnchor` on that group, so other addons (for example Framework unit frames) can anchor to it and sit next to your Clockwork layout.
- One per layout. Groups with only buff / debuff icons, empty groups and the whole layout cannot hold it.
- It keeps its place across /reload and login, also while the group is hidden (for example before you have a target).
- In combat it follows the group when your shapeshift form or stealth changes its size (for example a Druid's Cat / Bear / caster layout). Other size changes catch up when combat ends.
- Nothing ticked = no frame and no cost.

**🐻 WoW Forever: Dire Bear Form counts as Bear Form**
- Your Bear Form settings (show / hide rules, per-form spells and power) now also work in Dire Bear Form, and the designer shows one Bear row. Your existing settings are kept.

### Fixes
- **Missing-buff reminders hide in combat:** a "missing buff" icon now hides when you cast that buff in combat, instead of staying until combat ends.
- **Trinkets after login and loading screens:** equipment and trinket-buff icons no longer show a question mark after you log in or zone in.
- **Recharge timer for spells with charges:** an Ability icon of a spell with charges (for example Healing Stream Totem, Lava Burst) now shows the recharge swipe and timer, like the Charges icon. It only turns gray at 0 charges.
- **Live bar settings apply at once:** changing Auto width, "Keep its place while hidden" or "In combat: Keep its width / Follow the row" while In combat is Live now updates your bars right away, without a /reload.
- **Reload questions instead of chat lines:** switching In combat Live / Frozen, turning Masque skinning off and the Coolinator import now ask "Reload now?" with Yes / No. If Coolinator is turned off, the import offers "Enable and reload".
- **Item stacks:** an icon holding several ranks of one item (for example potion ranks) shows a rank you still have and hides when every rank is at 0.
- **Power bar tick marks:** a tick mark set to Percent stays between 1 and 100 (the box shows a % hint).

Existing designs and settings are unchanged.

## 1.8.33.1

Every fix below is for Retail and WoW Forever. A `/reload` is enough after updating (if you are updating from before 1.8.33, quit WoW and start it again once for 1.8.33's new glow files).

### Fixes - Frozen & collapsing rows
- **Side aura bars no longer leave an extra gap next to multi-row icons:** When a collapsing row stacked two or more icon rows that tracked both your buffs and target debuffs on different rows (for example Tidal Waves on one row and Flame Shock on the other), vertical side aura bars were pushed one extra icon-width outward in Frozen, Live and out of combat. Side bars (and Shaman totem bars beside them) now sit flush at your normal spacing.
- **Single shown icon row no longer hovers in the middle beside taller vertical bars:** When a collapsing row or its middle icon column grows from the bottom (or top) next to a two-row-tall vertical aura bar, a single active icon row now stays pinned to the bottom (or top) edge instead of floating in the middle until a second row appears.

Existing designs and settings are unchanged.

### Still in progress (next update)
- WoW Forever: a "missing aura" reminder icon does not hide when the buff / debuff is applied while in combat.
- Frozen: totem bars keep their space while the totem is down (the row does not close up yet; nothing overlaps).
- Live: the combo point bar width can be off in combat.

## 1.8.33

Every change below is for Retail and WoW Forever. **Full WoW restart needed after updating** (new files) - quit WoW and start it again; a /reload does not load new files, and the new glows can be missing or look wrong until you restart.

### ✨ Highlights - what's new

**🔆 Brand-new glows + a new "Flash" effect**
- **Pixel glow:** 16 short, crisp dashes marching round the icon, in a brighter shade of your glow colour.
- **Marching ants:** a thin ring with a soft halo and 4 bright streaks travelling round it together.
- **Static glow:** a bright ring with a wide soft glow fading outward and a short glow fading in over the icon edge.
- **NEW - Flash** (icon window > Active tab): the ring lights up, two light sweeps race along the edges, then it fades while sparks drift away - every 2 seconds while the state lasts. Uses your glow colour; Direction flips the sweeps.
- **Lighter than ever:** no glow runs any code per frame any more - the game animates them on its own, even in combat inside buff / debuff icons.

**📋 Layouts per spec**
- Your layout lists show only the layouts of the spec you are playing - a Guardian druid sees Guard, a Feral druid sees CAT. No more scrolling past every spec's layouts.
- Presets stay shared by all layouts. Nothing is deleted or renamed; a layout you named yourself that belongs to no spec shows everywhere, so nothing disappears. On WoW Forever (one spec per class) the list shows your class's layouts.

**📤 Profiles - share your layouts as text**
- `/cwk` > Profiles: tick one layout or all of them and **Export**; paste a text and **Import**. The text holds each layout and every preset it uses, so it looks the same on another PC - WoW Forever and Retail read each other's texts.
- Same name? You choose: Overwrite or Import as copy ("Name (2)"). Your own presets never change. "Use for my current spec" makes the imported layout this spec's design. Design mode: the group menu has "Export this layout".

**🎨 Masque support**
- With Masque loaded: Behavior tab > Icons > **"Skin icons with Masque"** (off by default). One Masque group per preset, so each preset can wear its own skin. Clockwork keeps your size, glows, texts, states and swipe colour in place. Turning it off brings Clockwork's look back at once.

**🔗 Smarter buff / debuff icons (linked auras)**
- Spells whose aura has another id now show the aura worth tracking, from the game's own data - WoW Forever **Pounce shows Pounce Bleed (18 s)**, not the 2 s stun; Retail e.g. Corruption, Outbreak, Rake. The element window tells you what the icon shows. Want the other aura? Type its id in the Spell ID box.

**👓 Easier to read**
- Grey hint text in Clockwork's windows is much brighter: descriptions, notes, search boxes, greyed-out menu entries and the Spell ID / Item ID tooltip line.

### More improvements
- Coolinator import: "Flash" and "Marching ants" now come in as Clockwork's own Flash and Marching ants (before, both came in as Blizzard glow).
- Your glow numbers are kept; presets that still had the old default glow numbers switch to the new look by themselves (once), also in texts imported from an older Clockwork. Gap (Marching ants) now goes up to 48, Softness (Static glow) up to 16.
- Bar window: "Keep its place while hidden" is grayed out while In combat is Frozen (Frozen already keeps the place); your setting comes back when you pick Live.
- Aura pips / stack timers: at most 10 show in combat (Blizzard's aura buttons); the setting and a chat line tell you.
- New layouts and copies are numbered the same way: Name (2), Name (3).
- Masque: renaming or deleting a preset removes its old Masque group at once.
- Selecting several items: time color steps, color thresholds and the power bar Quick setup now apply to all of them.
- Design mode: the collapse warning badge sits outside the group box, so it no longer covers icons.
- Lighter: key presses no longer create tables on every press.
- Chat lines start with a gold "Clockwork:"; "Behaviour" tab is now "Behavior" (American spelling everywhere); "Bevelled" border is "Beveled".
- If the game refuses to create Blizzard's aura slots, Clockwork says so once in chat; a failing bar is reported once to BugSack.

### Fixes
- Totems (from 1.8.32.2, never released on its own): Frozen totem bars like Spirit Link Totem no longer overlap the icons next to them; a totem bar like Healing Tide Totem shows right after the cast, even when the game fills the slot a moment later.
- WoW Forever: a Pounce icon set to On: Auto showed nothing - Auto now knows Target for such spells.
- A proc glow turned on through a spell override (talent or proc) could stay off; Clockwork now also follows the Cooldown Manager's override changes (proc glow, key press look, keybind text, aura links).
- Switching the proc glow color between gold and pure white kept Blizzard's gold art.
- The ranged swing bar shows on Retail.
- Deleting a design with "%" in its name works.
- Coolinator: a failed reset changes nothing, and an icon the import can't read is skipped on its own instead of its whole layout.

Existing designs and settings are unchanged (apart from the glow look above).

### Still in progress (next update)
- Frozen: totem bars keep their space while the totem is down (the row does not close up yet; nothing overlaps).
- Live: the combo point bar width can be off in combat.

## 1.8.32.1

This update also includes 1.8.32 (never released on its own). Every fix below is for Retail and WoW Forever unless it says otherwise. A /reload is enough after updating.

### New
- Totems: aura bars and icons for spells that summon a totem now show while the totem is up, with its own timer. Shaman totems (Healing Tide, Spirit Link, Healing Stream and every other totem), and the other spells that use totem slots (Paladin Consecration, Warlock demons, Priest Shadowfiend, Monk invokes). Before, these never showed, because a totem puts no buff on you.

### Fixed - Auto width bars
- Auto width bars follow their row again, like in 1.8.31: they change size with your forms, in and out of combat, with Collapse in combat set to Live or Frozen. (Before, a bar kept the width of the form you pulled in for the whole fight.)
- Bars that hide when idle (swing timer) or show only in one form (combo points, cat energy) no longer take a wrong or old width.
- Fixed bars becoming about 3 times too wide after opening design mode while their group was hidden.
- Frozen: an Auto width power bar no longer shrinks to a tiny size at the pull.
- Cast bars keep their width in combat by default, so they never shrink to a side bar's width.
- The bar's "In combat" choice (General tab) is still there: "Follow the row" (new default) or "Keep its width" (default for cast bars). If you picked "Keep its width" on a bar in 1.8.28 to 1.8.32, please pick it again - those versions did not save that choice.

### Fixed - Totems
- Totems in slot 5 and 6 now show (when 4 totems were already up).
- The Healing Rain bar shows the Healing Rain buff, not the Surging Totem timer, and no longer shows twice (Frozen).
- Live: totem bars get their own place and no longer sit on top of the next bar.
- A totem you cast for the first time in a fight is recognised more often.

### Fixed - Charge bars
- The recharge now fills and counts down in combat too, also in Mythic+ keys and boss fights (it stayed empty there).
- In combat the recharge no longer flashes on the left (ready) segment before jumping to the right one: the game places it on the recharging segment.

### Fixed - /reload in combat, keys and raids
- After a /reload in a Mythic+ key, a boss fight or a raid: the second row of icons no longer sits on top of the first one.
- After a /reload in combat in a key: vertical aura bars, pip bars and stack-timer bars show again (they stayed hidden until the key ended).
- WoW Forever: after a /reload in combat, the layout catches up again.

### Fixed - Layout
- Frozen: a bar hidden at the pull (e.g. Enrage) no longer overlaps the icons when it shows up - its place opens at the pull.
- Frozen: Restoration Shaman's aura rows no longer float above the cast bar in combat.
- A vertical bar placed directly in a scaled row is now as tall as the other side bars.
- Glows: Blizzard's proc glow no longer covers an icon's cooldown swipe or its stack number.

### Still in progress (next update)
- Shaman, Live: Healing Tide Totem can be missed when the game reports the totem a moment after the cast (about 0.1 s).
- Shaman, Frozen: side totem bars (Healing Tide, Spirit Link) can still move or overlap when a totem drops mid-fight.
- Live: a combo point bar inside a collapsing row can't follow the row's width in combat (Frozen is fine) - the game hides that width from addons in combat.

Existing designs and settings are unchanged.

## 1.8.31
- New: item buffs. An aura icon can now show the buff an item gives you: a trinket's on-use buff, a trinket proc (Equip effect) or a potion. Retail and WoW Forever.
- In the buff picker, "Item buffs" comes first: Trinket 1 / Trinket 2 (follows the slot, also after a gear swap) or an exact item (your trinkets, potions in your bags).
- It works like every aura icon: hidden while the buff is not on you (takes no place unless "Keep its place while hidden"), shown in combat, works in collapsing rows, with Show / Hide rules, glows and sounds.
- Clockwork finds the buff from the game's own data, the item's use spell and its tooltip. For the few procs the data can't link, it learns the buff out of combat the first time it sees it. The new "Item" tab shows the buff IDs and where each came from; "Forget learned ids" (or `/cwk itemauras forget <itemID>`) clears one item, `/cwk itemauras reset` clears all.
- Lighter in combat: proc glow, glow lines, timer text, the key press look and the rotation highlight are now made before the fight, not on their first show in combat.
- Lighter glow animation: the traveling glow / marching ants redraw at most about 60 times a second and only move pieces that moved. Same look and speed.
- Faster proc glow checks.
- Errors now show in BugSack (or the game's error window): if an icon or bar fails to update, Clockwork reports it once instead of failing silently.
- Fixed: an error when a bar leaves a collapsing row that stays a collapsing row (e.g. a bar dragged out of a side-bar group).
- Existing designs and settings are unchanged. Restart WoW fully after updating (new files) – a /reload is not enough.

## 1.8.30.2
- Collapse in combat (Live): a row of aura icons no longer slides to the side when it holds an aura you haven't learned or an ability Clockwork hides itself (seen on Guardian with Ravage not learned).
- The same fix for a row holding a group that a Show / Hide rule or a form hides in combat, and for a whole row hidden by its own rule (the next row no longer sits a row too high).
- Rows with bars on the left and right of a middle of icons: the side bars no longer get pushed outwards when an aura is up behind one that is down. At most a one-frame flicker remains when an aura changes.
- Works for every class and spec, Retail and WoW Forever. Nothing changes out of combat, no settings changed. A /reload is enough after updating.

## 1.8.30.1
- Design mode: the move handle now sits in the center of the selected group, icon or bar. Every other control stays where it was.
- Design mode: hovering any group, icon or bar shows a soft gold outline; the selected one keeps the full gold outline, with a thin dark line around it so it reads on bright backgrounds.
- New `/cwk livetint` (debug): see-through colors on the boxes the in-combat collapse uses, for a screenshot when you report a layout problem.
- `/cwk debug` now also saves the in-combat collapse state. A /reload is enough after updating.

## 1.8.30
- Starter layouts: new players get a "Choose a starter layout" window with a ready-made layout for their class and spec (Compact, Wide, Healer).
- Every Retail spec and every WoW Forever class covered; spell IDs checked against the game data.
- `/cwk starter` adds a starter layout any time, without deleting anything.
- Existing designs and imported profiles are never touched; never shown in combat.

## 1.8.29
- Cleaner addon folder: Core, UI, Display, Tracking, Designer and Media.
- The three largest files are split into smaller ones by job.
- No change in behavior. Restart WoW fully after updating (files moved).

## 1.8.28.1
- New icon presets hide the GCD swipe by default; existing presets keep their setting.

## 1.8.28
- `/cwk tour`: shows every window and tab by itself, 4 s each.
- Auto-width bars: per bar *In combat: keep its width* (default) or *follow the row*.
- GCD swipe is now a per-preset look setting (Show / Hide).
- Aura icons remember which unit an aura was seen on across sessions.
- Blizzard proc glow never flashes the whole animation sheet on the first proc.
- Design mode: a selected group's controls sit outside its children, never over them; the design menu works with secret geometry.

## 1.8.27
- Collapse warnings: clearer causes, a one-click Fix where a size fix helps, "move it out" for a non-aura icon in the middle, one warning per row.
- Design mode stays clickable after leaving and re-entering in all cases.

## 1.8.26 / 1.8.25
- Safer handling of secret values and secret geometry in combat.
- Readable bars (cast bar, stack timers counted from casts) take and give back their place in combat.
- Two-unit rows (your buffs + the target's debuffs) collapse in Frozen mode too.
- In combat collapse defaults to Frozen; Live stays available as an option.
- `/cwk debug` dumps the live layout engine for bug reports.

## 1.8.24 / 1.8.23
- **Live collapse in combat**: setting *In combat: Live / Frozen*.
- Cast bar Show / Hide rules; *Keep its place while hidden* also covers rule-hidden.
- Window polish: hints never cover labels, tabs as wide as their text.

## 1.8.19 – 1.8.20
- **Tidy wrappers** (`/cwk tidy` and a design-mode button): removes one-item wrapper groups only where nothing on screen moves. One undo step.

## 1.8.11 – 1.8.12
- Cast bar latency is a regular bar text.
- Aura bars read through the shared aura cache (fewer calls per refresh).
- Code clean-up and dead-code removal.

## 1.8.10
- **Single-Button Assistant icon** (Retail): shows Blizzard's current suggestion with its keybind.

## 1.8.6 – 1.8.9
- Hidden = no place: anything hidden takes no space in its row or column.
- Design mode: faster, Alt+drag = free move, Snap box and Grid W / H in the toolbar.
- Aura lookup caching.

## 1.8.4 – 1.8.5
- Spells you haven't learned are hidden in play and drawn gray in design mode.

## 1.8.0 – 1.8.3
- Major lightweight pass: about 76 % fewer objects, 70 % less garbage, zero idle per-frame updates.
- `/cwk debug` collapse report names the failing row, icon and check.