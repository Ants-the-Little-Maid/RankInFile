# Changelog

## 0.5.0-beta1 (2026-12-23)

Beta: not yet checked in the Forever client.

- Up to 24 spells per character, up from 12. New floating buttons 13 to 24 start in a second row under the first 12.
- Key bindings for each rank. Options > Keybindings has a Rank in File section where each button can have keys for its chosen rank, its lowest rank, one rank below the chosen one, and Rank 1 to 12. Rows are named after the button's spell, for example "Button 1: Frostbolt Rank 3". A key for a rank you haven't learned casts nothing.
- The existing button key bindings moved from the AddOns section to the new Rank in File section. Keys already bound stay bound.

## 0.4.3 (2026-11-10)

- Removing a button now empties it, so a key still bound to it no longer casts the old spell.
- `/rf set` and `/rf add` with a spell that has nothing castable in your spellbook (a passive, say) are refused, instead of emptying the button or making an empty one.
- Ranks sort correctly while some rank names haven't loaded yet, and a rank carried over from Rank Flyout waits for its name instead of falling back to the highest rank.
- A Shift-drag that is still going when combat starts is ended and saved there. A spell dropped on a button in combat stays on your cursor.
- The rank menu stays on screen when the list is long.
- In the spell picker, clicking a spell while still holding the last spell's macro picks up the new one.
- `/rf scale` and `/rf reset` say what they did.
- Less repeated work: a burst of spellbook updates rebuilds the buttons once, and hidden floating buttons are no longer redrawn.
- Coming from 0.4.0: the first character you log in with takes the 0.4.0 buttons for spells it knows, plus any its bar macros or key bindings use. The old account-wide set is then removed from the saved settings. Buttons a character already has are not changed. Other characters that haven't logged in since 0.4.0 start empty.

## 0.4.2 (2026-11-07)

- Coming from 0.4.0: each character now keeps the 0.4.0 buttons for spells it knows, plus any its bar macros or key bindings use. In 0.4.1 the first character to log in took every button, even one that couldn't cast them. Characters that already logged in with 0.4.1 keep what they have and pick up any missing buttons for their spells.
- Rank in File now only makes, updates and deletes character macros. Account macros are shared by all your characters, while each character's buttons differ, so one character could rewrite or delete another's bar macro. With the character macro slots full, it asks you to free one instead of making an account macro.
- The rank menu stays beside the bar slot you last right-clicked, instead of moving back to the first slot holding the macro whenever the bars change.
- Removing a button forgets which old Rank Flyout button moved there, so a late Rank Flyout macro or key binding can't land on the spell that takes that number next.
- Less repeated work once every 0.4.0 button has been taken or removed.

## 0.4.1 (2026-11-07)

- **Buttons are now saved per character.** Each character has its own 12 buttons, with their own spells, ranks and positions, so a rank chosen or a button removed on one character no longer changes another's. Menu direction, scale, lock, floating buttons and the minimap button stay shared.
  - Coming from 0.4.0: the first character you log in with keeps all of 0.4.0's buttons. Each other character keeps the ones its bar macros and key bindings use.
- Right-clicking a bar slot opens the menu beside that slot, even when the same macro is on more than one slot. (In combat the menu can't move, so it opens where it last was.)
- Moving over from Rank Flyout:
  - Spells with brackets in their name, such as Faerie Fire (Feral), now move correctly.
  - Two old buttons for the same spell (say Rank 1 and Rank 4) stay as two buttons instead of being merged.
  - Key bindings move only with their button's macro, so a key never lands on a button holding a different spell.
- A button keeps its chosen rank while the spellbook doesn't list its spell.
- Macro names cut to 16 characters no longer split a letter in non-English clients, and a macro that WoW stores slightly differently is edited once instead of over and over.
- Less repeated work: a rebuild updates each button and macro once, and a burst of macro changes is checked once.

## 0.4.0 (2026-11-07)

- Renamed from Rank Flyout to **Rank in File**. The addon folder is now `RankInFile`, and `/rankinfile` replaces `/rankflyout`. `/rf` is unchanged.
- Moving over: on each character, Rank in File finds Rank Flyout's bar macros and turns each one back into a button, keeping its rank. The macros stay in the same bar slots and now click the new buttons. Rank Flyout key bindings move across too. Other settings (positions, menu direction, scale) start fresh, and floating buttons start hidden (`/rf float on`). If Rank Flyout is still enabled, nothing moves until it is disabled.

## 0.3.1 (2026-11-06)

- Fixed a flood of Lua errors in dungeons. Inside instances WoW hides cooldown times from addons as "secret" values, and Rank Flyout passed them straight to the cooldown swipe. Cooldowns now go through WoW's duration objects, which addons are allowed to use there. If those aren't available, the swipe is just left blank.
- The usable and range tint ignores secret answers instead of reading them.

## 0.3.0 (2026-11-06)

- Spell picker: a spellbook-style window (minimap button or `/rf spells`) with a tab per school. Click or drag a spell to put its macro on your cursor, ready for an action bar slot. Right-click an added spell to remove it. Spells can also be dropped onto the picker from the spellbook or bars.
- Minimap button: left-click opens the picker, right-click opens settings, drag to move. `/rf minimap on | off`.
- All earlier commands still work.

## 0.2.0 (2026-11-06)

- Drag a Rank Flyout button onto an action bar to drop a macro there. The slot's own hotkey casts the chosen rank, and right-clicking the slot opens the rank menu beside it.
- The slot shows the rank's icon, tooltip, cooldown and range, labelled "Rank 3".
- `/rf macro <n>` and `/rf float on | off`.

## 0.1.0 (2026-11-06)

- Secure buttons that hold one rank of a spell, with a pop-out menu for swapping ranks, even in combat.
