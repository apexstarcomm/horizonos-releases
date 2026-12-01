# What's new in HorizonOS

Newest build first. PTB builds are numbered `<next stable>-ptb.<build>`,
one build counter that never resets; a stable is a PTB promoted as it was.
The same notes appear on the update screen in the app when a build is offered.

## 2026.12.1-ptb.2 — 2026-12-01

- Fixed 2026.12.1-ptb opening on an empty black window: the Star Map, the first page HorizonOS shows, failed to draw until a planet or moon was in focus, and took the whole window with it.

## 2026.12.1-ptb — 2026-12-01

- Beacon now has a "We're done" button once a crew is on scene with you, beside Cancel: it asks "Mark this call as resolved?", tells the crew, and ends the call as resolved instead of cancelled, with no wait before you can send another beacon. Cancel stays, in quieter red text. Where Dispatch can't do it yet, you see Cancel alone, as before.
- The Star Map's "Save to" for one of your organization's sets now asks for the waypoint's name first, with an optional note and kind: nothing reaches your organization until you save, Cancel leaves no waypoint behind, and if your organization refuses or can't be reached the form stays open with what you wrote.
- The Star Map's right-click menu now shows the whole of "Save to" with the set and its organization, and stays on the map when opened near its right or bottom edge; the outline around the field you are typing in is no longer cut off when editing a waypoint; and setting up an organization's plan no longer says a channel you haven't been given is skipped after you chose to give it a radio.
- Waypoints and the Star Map now show the waypoint sets your organizations keep in Stratax, grouped under each organization: if your organization lets you edit a set you can rename, annotate and remove its waypoints, add your own waypoints or a spot on the map to it, and save a copy of any of them as a waypoint of your own. An officer who sets who may edit a set sees their organization's sets like everyone else, and one set or waypoint the Agent can't read no longer hides the rest.
- The Radio's Import plan now lists the channel plans your organizations publish in Stratax: pick one to set it up on your radios, and it tells you when a plan has an update, is no longer shared, or has a channel your organization hasn't given you yet.
- The Agent can now read the channel plans your organizations publish in Stratax, ready for the Radio to offer them in a coming build.
- The Agent can now read the waypoint sets your organizations keep in Stratax, and add, edit and remove a set's waypoints as you, ready for the Waypoints page to offer them in a coming build.
- Beacon and Dispatch now show the organization a crew member is flying for, after their handle, when they hold one of their organization's dispatcher or responder seats, and Dispatch's heading shows yours beside your role.
- A new key in Settings › Controls, Save what the screen reader sees, keeps the screen reader's next few frames on your game PC when the scan mass or your position reads badly, so they can go with a bug report; of the top-right corner it keeps only the lines it reads, with your handle and everything else blacked out.
- The screen reader reads the scan mass again in the current game build, which draws the scanner's numbers with red and cyan fringes, and it no longer takes the compass's numbers for a mass when no rock is scanned.
- When a contact's name and distance slide over the scan mass, the screen reader now waits for them to move off instead of reading a wrong number, such as 1,800 for 6,800.

## 2026.11.25-ptb — 2026-11-25

- The Radio's cards now keep one width however many radios you have and whether a radio's details are open, talk, listen and Starcomm Alert cards are laid out alike so their controls line up, listen radios sit in their own section under your talk radios, and each card is shorter, with who's talking on one line.
- On a narrower window the Radio's rows now start with each radio's name, shown in full, before its status and frequency, and talk and listen rows line up.

- The Radio's band scope now names only your own radios and the channel you point at or tab to, plus directory frequencies once it shows 30 MHz or less, and never cuts a name short.

- On the Radio, tap or click the microphone before a radio's name to make your talk key talk on it, without opening the radio's page.
- On the Radio, the radio your talk key talks on now has a microphone before its name, on a touch screen too, so you can see at a glance which one you'll be heard on.

- When Link Protocol is down, the Radio now says so once at the top, with what still works, instead of on every radio; with HorizonOS on your game PC away, the page keeps its Radio heading; and with no radio to talk on, the talk button is no longer a red error.

- On a wide screen the Radio's cards now spread across the page instead of bunching on the left, and your listen radios sit beside your talk radios when there's room, so every radio is in view at once.
- A quiet microphone is now brought up to a normal speaking level on its own, so other players hear you clearly without you turning anything up; Settings › Audio › Input gain is still there for a microphone that needs more.
- On Market, a commodity's best sale and cheapest buy now always fit their cards, even for a price in the tens of millions in the panel beside the list; a long price steps down one size there instead of running past the border.

- The in-game overlay now matches the app: an old location, no fix, an error or an advisory alert shows in the warning yellow rather than your livery colour (which now only means you), the selected Command row is highlighted with a full-height bar, and panel headings use the app's monospaced labels.

- Mining and Blueprints now show the trail of where you came from, as the Star Map and Waypoints do, when you arrive from an ore's "Refines into" or a blueprint's ingredient, so you can step back along it.
- While the Star Map loads, its Universe button looks like the one on the loaded map, and the Universe list's filter has a clear button, with Escape emptying it before a second Escape closes the list.

- The Dispatch board is now a titled list like the other pages' lists: calls are rows rather than separate cards, and the call open beside the board is marked with the same highlight and bar, keeping each call's priority chip.

- The Radio page opens like the others: its title, Link Protocol status and Zulu clock on one row, and Frequencies, Add radio, Plans and Log on a row of their own under it, inside the page margins; the "No position yet" note is a plain line under them.
- While the Star Map loads, its Universe button looks like the one on the loaded map, and the Universe list's filter has a clear button, with Escape emptying it before a second Escape closes the list.
- Settings' search now sits in its own row under the title, with a clear button and Escape to empty it like every other search, and the Show, Hide and Refresh buttons on the Controls page are accent links you can see focus on.
- Back and Close stay in reach while you scroll a blueprint or a commodity, and the Star Map's and Settings' Back buttons sit on their own row above the page, as on every other page.
- Market's commodities and your waypoints are now links, so a middle or Ctrl-click opens one in a new tab as Mining's and Blueprints' rows do, and while picking waypoints with Select the one open beside the list keeps its bar, so you can tell it from the picked ones.
- When HorizonOS on your game PC or Dispatch isn't answering, Dispatch, Beacon and Settings now say so in the same yellow note the other pages use, and Settings' note offers Choose your game PC instead of "Find an agent"; notices that need a newer HorizonOS or a fresh sign-in are one plain line with their button.
- Dispatch's and Beacon's call headings and section labels, and the Star Map's Labels menu heading, now match the other pages: the same bold title, and labels in the brighter grey.
- Market, Settings and the Radio while it isn't connected now use the same page margins and spacing as every other page, a little tighter on a tablet in portrait.

- The sign-in screen now says first that signing in is what lets you call for help, with a beacon or on the Radio, and that it takes a minute at UCI.
- Empty, loading and failed lists say so the same way everywhere: Waypoint sets offer New set when you have none, Radio's Frequencies, Dispatch's filters and the Star Map's Universe list offer a way back out when nothing matches, Market says why the commodities didn't load, and a failed refresh of your sets no longer shows "[object Object]".
- On Beacon, the type you pick is marked with a check and a thicker edge, the form says a beacon calls the crews on duty to you, and the note about signing in again for your RSI handle sits under Send instead of above the choices.
- Beacon opens with its name at the top left like every other page, with your open call's code and where it stands beside it, and the form below keeps its own "Send a beacon" heading.
- Market says how many commodities it lists beside its title, and the row of filter chips under its search only shows while a filter is on, with "N matches" beside them; Blueprints' Sort button and category list now look and behave like Mining's.
- On the Waypoints page, Add and New set now sit at the end of the search and filter row beside Select, and New set asks for the name in a small box under the button; on Blueprints, Craft list moves to that row's end too.

- The report sheet is a proper dialog you can use by keyboard, with every field named, buttons big enough to tap, and plain words throughout; Esc puts you back on the button that opened it.
- Radio cards line up with each other whatever a radio is called: a long name stays on one line and ends in "…" (the whole name shows on hover), selecting a card no longer squeezes it, "Quiet" is said once, the push-to-talk key is labelled on the radio it talks on, and the "…" menu is gone, since Remove is on each radio's page.
- Search has a button in the header, so a tablet can open it too; it is a proper dialog you can use by keyboard (arrow keys walk the matches, Esc puts you back where you were), says what each match is in words, and opens a place that isn't on the map yet once it has loaded instead of asking you to search again.
- On the Waypoints page, Select now sits at the end of the search and filter row, like the other pages' buttons, instead of on an empty row of its own above your waypoints.

- On Dispatch, the All, Needs crew and Mine filter and the On duty switch now sit in their own row under the title, as the other pages' controls do.

- Radio cards line up with each other whatever a radio is called: a long name stays on one line and ends in "…" (the whole name shows on hover), selecting a card no longer squeezes it, "Quiet" is said once, the push-to-talk key is labelled on the radio it talks on, and the "…" menu is gone, since Remove is on each radio's page.
- On the Waypoints page, Select now sits at the end of the search and filter row, like the other pages' buttons, instead of on an empty row of its own above your waypoints.
- A tablet in landscape now shows your destination in the header, with its Clear button, shortening a long name to fit; the waypoint set and commodity board panels fit a resized window.
- The header, the page list and the shared lists are easier to read: no text smaller than the app's smallest size, places and values in the brighter grey, the header's Clear and alerts buttons big enough to tap, and the catalogue version and game build gone from the header and page list (the game build is in Settings › About).
- Reduce motion in Settings now calms the whole app, not only some of it; the page list shows each page's real shortcut (Alt+1 and so on, or yours) instead of its position, and is easier to reach by keyboard and screen reader, with a window title that names the page; Settings › Controls lists the / and , keys.

- The Star Map's toolbar, zoom and bottom buttons show a clear focus ring and grow to touch size on a tablet, its filter and coordinate-menu rows are full-size, and Show everything or Navigation defaults in the filters can be undone.
- On the Star Map, a waypoint says where it is the way the Waypoints list does, times read "2 min ago" with the exact time on hover, every coordinate has three decimals, and heights and measured distances are written like everywhere else in the app.
- The Star Map's search box works like the other search boxes: it has a clear button, a screen reader names it and says how many places match as you type, and the Universe drawer's filter has a name too.

- An update another device asks for has its own Not now button beside Install, and every message's close button is bigger and drawn.

- Messages at the bottom of the window stay long enough to read, longer for longer ones, and errors or notices about a tool acting for you stay until you close them; their buttons are bigger and show where focus is, and a screen reader hears a broadcast alert once rather than again every minute as its countdown changes.
- The way-back bar over the map and waypoints names where it goes and shows each step by its name, list rows mark the open one with the same bar everywhere, and text fields are taller with a clear focus ring.

- Settings › Integrations says how long ago each token and paired device was made, with the date and time beside it, instead of only a bare date.

- Times on Beacon and Dispatch read one way, "12 min ago", with the exact time when you point at them: a closed call says when it closed ("Resolved 19:51") and an open one when it came in, and a past call's steps and messages carry their date.

- The Star Map's details panel and Universe drawer read more easily: their text is on the app's own sizes, nothing in the panel is smaller than 11 pixels, and labels, times and counts are no longer drawn in the faintest grey.
- The Star Map speaks plainly: every place says Route here and Add waypoint, your own spot is Mark my position, contracts are Contracts everywhere, notes about where its data comes from are gone, and on a tablet measuring tells you to tap Measuring… to end.
- Mining now says where a body is in full, "Moon of Crusader · Stanton" rather than "moon · Stanton", on an ore's page and among the bodies that have all of your ores.


- Settings says each thing once: Connection's note only says it's trying again and what waits, Account's waypoints row only says what its buttons do, and a position that can't be placed says why at the row, what to do next, and offers Try again when that helps.
- Every "are you sure" now works the same way: the safe choice comes first and has the focus, Escape keeps things as they are without closing the panel around it, focus returns to the button you pressed, and closing a call says "Closing the call…" until it is gone.
- The way-back bar over the map and waypoints names where it goes and shows each step by its name, list rows mark the open one with the same bar everywhere, and text fields are taller with a clear focus ring.
- On Dispatch, a second press on the duty switch or a call's priority while the first is still going through is ignored, so a quick double tap can no longer undo itself.
- Every "are you sure" now works the same way: the safe choice comes first and has the focus, Escape keeps things as they are without closing the panel around it, focus returns to the button you pressed, and closing a call says "Closing the call…" until it is gone.
- Market and Blueprints now use one word for one thing: trade rates and profits say aUEC, a trade's details read as sentences, the sort says "Best sale" like its column, a blueprint says "How to earn it", "Try All systems" shows only when it would help, and a craft list link on an older HorizonOS says that it needs an update.
- A failed update now says in plain words what went wrong and what to do (check the connection, free some space, wait for the next build), with the technical text behind Details, on the update window, in Settings › About, in the update toast, and for an update of HorizonOS on your game PC.
- Times read the same way everywhere, such as "4 min ago" or "2 h ago" rather than "4m", "1.5 h ago" or "40s", and hovering one shows the exact date and time.
- Every "are you sure" now works the same way: the safe choice comes first and has the focus, Escape keeps things as they are without closing the panel around it, focus returns to the button you pressed, and closing a call says "Closing the call…" until it is gone.
- Times in Market and Blueprints now read the same way as the rest of HorizonOS: "3 d ago" with the exact date and time on hover, prices say "typically reported 3 d ago", and a held blueprint says "Earned 3 d ago" with the date beside it.
- When the Star Map can't load, it says why once, with the one button that helps (Try again, Sign in or Choose your game PC), and a contract board, a contract's description or "Show more" that fails to load now says so with Try again instead of vanishing.
- The Radio's transmission log and each radio's "Heard on this radio" now say how long ago each was heard as well as the Zulu time, a radio's last talker shows the exact time when you point at it, and your shared plans say when they were made and until when they work.
- Times read the same way everywhere, such as "4 min ago" or "2 h ago" rather than "4m", "1.5 h ago" or "40s", and hovering one shows the exact date and time.
- Every "are you sure" now works the same way: the safe choice comes first and has the focus, Escape keeps things as they are without closing the panel around it, focus returns to the button you pressed, and closing a call says "Closing the call…" until it is gone.
- Beacon's "What Dispatch will see" now tells the truth when you're landed (Dispatch gets the place, not your spot) or your last position is from another system, a past call has its Back to Beacon at the top, past beacons that didn't load have a Try again, and "People with you" is now "How many of you? (counting you)", shown to the crew as People.
- A call's thread on Beacon and Dispatch now says "Loading the thread…" until it has loaded, and says why when it can't, instead of "No messages yet"; and crew with Dispatch open hear what the caller writes, read out for screen readers like Beacon's crew messages.
- Every body and place on the Star Map has its own address, so Back steps between the places you picked, a reload stays where you were, and a link opens the place it names.
- On the Radio, buttons are named by the words they show so voice control can say them, memories look the same in the tune dialog and on a radio's page, the level sliders and plan checkboxes match the rest of HorizonOS, and the band scope's tuning handle is easier to hit.
- Enter now works in the Waypoints fields: it looks up or adds a share code, names a new set, renames one, invites someone and makes a share code; the code and invite fields have visible labels; and Beacon's choices move with the arrow keys and show where the keyboard is.
- When HorizonOS on your game PC stops answering, Market and Blueprints say so and keep the last prices, blueprints and craft list on screen, with stars and marks waiting until it's back; anything that failed to load meanwhile loads again by itself when it returns, and Trade no longer quotes another ship's hold in its last line.
- A call's place reads from the spot outward, as waypoints do ("Near Lorville, on Hurston · Stanton"), and numbers, money and distances are written the same way on every page and every device.
- With a screen reader, the blueprint open beside the list is announced as current once, not twice.
- A call's thread on Beacon and Dispatch now says "Loading the thread…" until it has loaded, and says why when it can't, instead of "No messages yet"; and crew with Dispatch open hear what the caller writes, read out for screen readers like Beacon's crew messages.
- A radio's page now says in words why a voice's range is unknown, that a radio must be on to tune it, and that updating HorizonOS on your game PC brings Mute, instead of keeping each reason in a tooltip a tablet can't show.
- On Settings › Controls a screen reader hears which action each key belongs to, "unbound" is readable, a key your game PC isn't watching says "Not watched" instead of "Disabled", binding a stick no longer repeats its countdown aloud, and why push-to-talk's Hold or Toggle can't change is in the row instead of a hover.
- The Blueprints list now sits in its own titled panel like Market's and Mining's, and turns into cards by the room it has rather than the window's width, so it reads well beside an open blueprint.
- Settings › Integrations says Saving…, Saved or Not confirmed with Retry under each change like the other game PC pages, no longer claims "No paired devices" before your game PC has listed them, and a sign-out your game PC didn't answer now says you're still signed in.
- The Star Map's body facts now say "reading…" while they load, "couldn't read" with Try again when they fail, and "update to see" with one line asking you to update HorizonOS on your game PC when it is too old to show the law and contracts, so "—" only ever means there is nothing to show; on a tablet, the facts under a selected place now say which body they are for.
- When the Star Map can't load, it says why once, with the one button that helps (Try again, Sign in or Choose your game PC), and a contract board, a contract's description or "Show more" that fails to load now says so with Try again instead of vanishing.
- Times read the same way everywhere, such as "4 min ago" or "2 h ago" rather than "4m", "1.5 h ago" or "40s", and hovering one shows the exact date and time.
- Every "are you sure" now works the same way: the safe choice comes first and has the focus, Escape keeps things as they are without closing the panel around it, focus returns to the button you pressed, and closing a call says "Closing the call…" until it is gone.
- Updating HorizonOS works the same from Settings › About, the update toast and the update window: while Star Citizen runs, each says the update waits for it and offers Install anyway or Not now, the release notes read as a list everywhere, and the toasts say "HorizonOS on your game PC" instead of "the Agent".
- A recipe part you can buy now shows its price the way Market does: the price each, where, which system and how old the report is, with Market's Route button and no "Verify" warning on every part.
- Enter now works in the Waypoints fields: it looks up or adds a share code, names a new set, renames one, invites someone and makes a share code; the code and invite fields have visible labels; and Beacon's choices move with the arrow keys and show where the keyboard is.
- When prices, trades, blueprints, your waypoints or your sets can't load, the message now offers the button that helps, such as Sign in, Choose your game PC or Update HorizonOS, instead of always Try again.
- When HorizonOS on your game PC stops answering, Market and Blueprints say so and keep the last prices, blueprints and craft list on screen, with stars and marks waiting until it's back; anything that failed to load meanwhile loads again by itself when it returns, and Trade no longer quotes another ship's hold in its last line.
- Waypoint sets no longer flicker "No sets yet" or "That set isn't here" each time they update: a failed update keeps the sets you had with a note saying so, the Sets tab says "Loading your sets…" the first time, bulk-deleting the waypoint you have open closes it quietly so Undo stays in reach, and while you select, other people's sets on the map can't be tapped open by mistake.
- Trade from here now says "Type your hold to see trades" when your ship's hold is all it is missing, says it once instead of three times, calls a terminal "Nearest" only when your position placed it, and its From, In and number fields are named properly for screen readers.
- The Star Map's details panel and Universe drawer are easier to use on a tablet and from the keyboard: section headers, a settlement's close button and the facilities toggle are full-size targets, lists grow to touch size under a finger, and every control shows a clear focus ring.
- Choosing your game PC is now a proper dialog that keeps the keyboard inside it, as pairing does, each Connect button names its PC, and a typed address is checked field by field the way Settings checks it, so a pasted "192.168.1.42:7801" fills both fields.
- When something can't load or save, every page now gives the same plain reason and the one button that helps: Try again, Choose your game PC, Sign in, or Update HorizonOS when the game PC needs an update.
- The Radio's transmission log now opens as its own page, so it works on a tablet too (under More on narrow screens), and when the frequency list can't load your orgs' directory it says that one rather than the whole directory.
- A radio goes by its name alone on the Radio: the frequency list no longer heads it "Talk radio 5" and the saved list shown while your game PC is away no longer numbers radios by their place in the list.
- The Star Map works from the keyboard: Tab reaches the toolbar first, then the map, where the arrow keys move it, + and - zoom and Shift+F10 opens the actions for its middle, then the places as one stop you move between with the arrow keys.

- The Radio's frequency list says while the directory is loading, and when it couldn't load says why with a Try again, instead of quietly showing nothing; a failed load is tried again the next time you open the list.
- The sign-in screen names what your UCI account is for (waypoints, blueprints, beacons, Dispatch and the Radio), its Approve it at UCI link opens your browser from the desktop app, and its footer says which game PC you're connected to with a Change button you can reach easily.

- Every page now says "Not connected" the same way, with a Choose your game PC button, and its loading, empty and error messages read in a brighter color with a bigger button; dialogs close with a bigger, clearer ×.
- A crew member is now "Taking it", "En route" or "On scene" on Beacon and Dispatch alike, your ship, armistice and jurisdiction show on your beacon without opening "Tell your crew more", the call radio and your own beacon on the board each have a button that takes you there, and importing waypoints from a file can no longer give two of them the same identity.

- The old Terminals page, switched off for some time, is gone: Market's terminal boards are the one place to see what a terminal trades, and the map no longer offers an empty Trade group.
- Trade from here now says "Type your hold to see trades" when your ship's hold is all it is missing, says it once instead of three times, calls a terminal "Nearest" only when your position placed it, and its From, In and number fields are named properly for screen readers.

- Choosing your game PC is now a proper dialog that keeps the keyboard inside it, as pairing does, each Connect button names its PC, and a typed address is checked field by field the way Settings checks it, so a pasted "192.168.1.42:7801" fills both fields.

- Mining's list shows its table whenever the list has room for it, as Market's does, instead of switching to cards on every window under 900px wide.

- When Link Protocol has no room for another radio of that kind, or a radio that only listens is keyed, the Radio now says so in plain words instead of the relay's own message.


- When Mining can't load the ores of a place you picked, it says so in place of the last place's ores, with the reason and the button that helps, instead of showing the old ores under the new name, and Identify says why its ores didn't load.
- When something can't load or save, every page now gives the same plain reason and the one button that helps: Try again, Choose your game PC, Sign in, or Update HorizonOS when the game PC needs an update.

- Mining calls everything an ore and tracking "Track", Identify's reading field has a label you can still see while typing, an ore's Back names the ore it returns to, and "Has all of" names its ores even while your game PC is away.
- The Star Map works from the keyboard: Tab reaches the toolbar first, then the map, where the arrow keys move it, + and - zoom and Shift+F10 opens the actions for its middle, then the places as one stop you move between with the arrow keys.
- On the Radio, Space on a focused button or switch now presses it instead of keying your radio, and the window's shortcuts no longer act underneath an open dialog.


- The Radio's warnings now say what happened and what to do in plain words, a refused channel is said once instead of twice, nothing pops up about reconnects the Radio sorts out itself, and the frequency list calls your memories "Memory 1" and organizations "Orgs" everywhere.
- Sharing a channel plan stops you ticking more than the 16 channels a plan holds and says so, instead of quietly leaving the rest out; Copy code says when the clipboard can't be used; a waypoint share's code pasted into the Radio's plan import now opens it in Waypoints; and a long plan scrolls inside its dialog so its buttons stay on screen.
- A commodity's page and every terminal's board now show the "Powered by UEX" badge and how old their own prices typically are, so the credit and the age stay in sight wherever prices do.

- Dispatch now says what is really wrong instead of "Dispatch is for granted crews" while it is still loading, when HorizonOS on your game PC needs an update, when Dispatch can't be reached and when you need to sign in; the board stays up with a note when it may be out of date, and a call's link says to go on duty, or that the call is on its way, instead of showing nothing.

- The game PC's setup screen reads like Settings, with each switch named for its question and the Game.log problem shown at the Game.log field, and reopened from the tray it says Save and restart and has a Cancel.

- An ore you track or stop tracking while your game PC is away is now kept on this device and handed over when it is back, instead of being undone, and Mining says so in one line.
- Clearing your craft list now asks first, with Cancel ready, and a star or a removal that HorizonOS on your game PC never answers now says "Not saved" instead of quietly flipping back.

- Revoking one of your channel plans' codes on the Radio now asks first, with Keep it ready, since a revoked code stops working for everyone and can't be brought back.

- On the Star Map, Esc closes one thing at a time: closing a menu, the Universe drawer or the Find field's text no longer also clears the place you had picked, and ending a measure in the System or Body view leaves your selection alone.

- The Alt+number page keys now open only the pages in your sidebar, so they no longer reach Dispatch unless you're crew, nor the Director recording tool.

- Mining says "Not connected" with Choose your game PC on its list, an ore and "Has all of" when your game PC is away, says what it is loading instead of empty column heads, and fills in by itself when your game PC comes back.
- Pressing Sync now twice, or routing to a waypoint while a sync runs, no longer puts the same waypoint on your account twice, every Sync now says "Syncing…" while it works, and Settings counts unsaved edits among the waypoints waiting to sync.

- A commodity's page now fits the panel beside Market's list on a wide screen: its best sale and cheapest buy sit side by side, with the Sell and Buy switch under them at every width.

- Pairing a device has a Choose your game PC button for when the address in use isn't yours, and a refused code now says it may also be too many tries, so wait a minute before typing it again.


- Mining's Identify no longer says "Nothing tracked yet" while the ores you track are still loading, and it and a blueprint's page now say "Not connected" with Choose your game PC when your game PC is away, instead of loading forever.

- The Radio's tune dialog no longer closes when you use Browse's Filters, keeps the keyboard inside it and hands it back when it closes, and says under each field why Apply is waiting, such as a missing passphrase or name.
- The in-game overlay page says "Hidden by its key" while the overlay is hidden, its Command row opens Command's key on Controls, your position now lives on Settings › Position alone with its Clear button, and push-to-talk's Default also puts Hold or Toggle back to the Agent's default.

- You can share a waypoint set with someone by their RSI handle: they join the next time they open HorizonOS signed in, the set's settings show who is still waiting and for how long, and people added by username before stay listed.
- Waypoints now say where each spot is the way players do, "Near Lorville · 4.6 km", in the list and on the waypoint's page, falling back to the planet or moon when nothing named is close, a set's waypoint says who added it and when, and when you're landed, Mark my position says plainly that the position is the place's and to type /showlocation for your own spot.
- Every setting that differs from its default now has a Default button, including those kept on the game PC (with an up-to-date Agent), each Settings page has "Reset this page", and every page shortcut can be found by search.
- A Dispatch call's thread now shows new messages as soon as they're sent instead of checking every 8 seconds, and a crew member who goes off duty still sees the calls they're on, with their threads kept up to date.
- Settings search finds every key on its own ("mute" finds both mute keys, and a radio's own key opens its folded group), the arrow keys and Enter pick a result, and a search with no match points you to the page that comes closest.
- Market shows each commodity's margin, best sale less cheapest buy, in the Prices list and on its page, with a Margin order to rank by it, whenever the server sends it, a commodity left off the list for want of a recent price still turns up under your search, and every failed load now has a Try again button.
- Settings speaks plainly: Connection no longer repeats its status in rows and only adds what was lost and what still works, Audio's Refresh list sits beside the microphone, Star Map's "POI counts in tree" is "Place counts in the list", Crowd data drops the game data version, and a fix from where you're landed says so without mentioning the log.
- A Dispatch call now offers exactly the buttons Dispatch says you may use on it, so a dispatcher can also close a call as resolved without being on it, and a button that would be refused no longer shows.
- Radio shows the right distance to other players in every system, and says "Range unknown" once your position is more than 30 minutes old.

- Every button and field in Waypoints, its share, import and set dialogs included, is now big enough for a finger, their labels are easier to read, fields are named for screen readers, and Add to set looks like the buttons beside it and says why when nothing can be added.

- On a tablet Settings opens on its list of pages and each page fills the screen with a Back button, on a mid-sized window the pages fold into one button so the settings get the width, and every page keeps its name in sight and remembers where you scrolled.

- Every step of your beacon now shows when it happened, so you can tell a call that is moving from one that is stuck, crew messages reach your call as soon as they are sent instead of up to 8 seconds later, and a refused beacon or cancel says exactly why.
- Market's Prices list loads in one go instead of page by page once both HorizonOS on your game PC and the server are up to date, and the list's Terminals column is gone to make room for the margin.
- Each Settings page now opens with its answer: what you're linked to and whether you're in a shard, which microphone and speakers are open, your push-to-talk key, whether the overlay is showing, your last fix, and who is signed in; pages say "Kept on the game PC" or "Kept on this device", and About shows just the app and game builds.
- Market keeps the list in sight: a commodity opens beside the list on a wide window, slides over it on a narrower one and fills a tablet's screen with Back, every terminal has one large Route button instead of small Map and Route to links (Map is on the terminal's board), every button is big enough for a finger, and illegal goods wear a red "Illegal" tag rather than the amber an old price uses.
- Closing a Dispatch call as a hoax or as caller gone now asks right there on the call, saying what follows, with "Keep the call open" ready as the safe answer and Escape to back out, instead of a browser pop-up.

- Dispatch's empty, off-duty and no-role screens each say what's happening in one sentence with one button (Go on duty, Open Beacon, Find your agent), and a screen reader now hears what moves on the board once each, such as "New P2 Urgent rescue call on Daymar" or "Ines_Marlowe is en route to the rescue on Daymar", while the waiting times stay quiet.

- Deleting several waypoints at once now offers Undo for a few seconds, revoking a share code or a set invite and taking someone out of a set ask first, and Share no longer has "Copy as text".
- Closing a Dispatch call as a hoax or as caller gone now asks right there on the call, saying what follows, with "Keep the call open" ready as the safe answer and Escape to back out, instead of a browser pop-up.
- A change on the Audio, Controls, In-game overlay or Position page in Settings now says Saving…, then Saved, right under the setting you changed, and if the game PC never confirms it the setting goes back to what the game PC has and offers Retry.
- Trade from here asks its question in one line, "From Lorville L19 · in a reference ship · 1,536 SCU · Elevator · legal only", with Change to open the full form and Done to fold it, and the trades now keep themselves up to date, so Ask again is gone.
- Sets in Waypoints say whose each set is, who else is in it and what you may do, have an On map switch, and every waypoint in a set opens a page of its own where you can route to it, show it on the map or copy it into your own waypoints, and an editor can take it out of the set after confirming.
- Trade from here says each thing once: the best trade is marked in place as row 1 instead of repeated in a card above, the line over the list says once that most trades pay only once (each such row wears a small "once" tag, with its own figure under More), a loop's time reads "round trip", and Market's header has one line saying how old the prices typically are instead of two clocks.
- Settings › Controls says once, at the top, where keys work, how to change one and that F13 to F24 never clash, so each row keeps only its own line, and the level and size sliders can be dragged from anywhere on a finger's height.
- Settings is easier to read and to use with a finger: help text is brighter, every button, menu, switch and field is big enough to tap, a changed setting has a Default button to put it back, and a joystick binding names the stick ("VKB Gladiator NXT EVO, button 12", or "A joystick" when its name isn't known), even with the Agent away.

- A call's thread on Dispatch and Beacon is no longer a small box with its own scroll: it scrolls with the call, brings each new message into view while you're at the end of it, checks for new messages as soon as you come back to the window, and Enter sends while Shift+Enter starts a new line, without sending in the middle of typing Japanese, Chinese or Korean.

- A waypoint now opens on a page of its own beside the list on a wide window, over it on a mid-size one and in its place on a tablet, with Route to first, where it is in words and coordinates, its note, kind and sets, a labelled edit form whose Save stays in view, and Delete set apart, while the list's rows simply say what each waypoint is, where, its kind and age.
- Your beacon's details now save themselves: each answer goes to your crew the moment you choose it, the people with you have − and + buttons, what you type saves when you pause or move on, and a line says when it last saved or why it didn't, with Try again.
- Settings is easier to read and to use with a finger: help text is brighter, every button, menu, switch and field is big enough to tap, a changed setting has a Default button to put it back, and a joystick binding names the stick ("VKB Gladiator NXT EVO, button 12", or "A joystick" when its name isn't known), even with the Agent away.
- On a tablet or a narrow window, a Dispatch call now opens over the board or in its place with a Back button, it docks beside the board only where both fit, and every button on a call, Copy, Send and the priority choice are big enough for a finger.
- Beacon is easier to use on a tablet: Send now sits straight under the type you pick, your call stands in two columns on a wide window with its progress and crew on the left and the messages and details on the right, every button and answer is big enough for a finger, and hints, crew states and times are easier to read.
- A commodity's page now opens with where it sells for the most and where it costs the least, each with its terminal and how old the price is, then the two lists, side by side on a wide window and one at a time behind a Sell / Buy switch (Sell first) on a narrower one, eight rows each with the rest a tap away.
- Waypoints has one toolbar: search, Mine or Sets, a Filters menu for place, kind and waiting to sync with each filter shown as a removable chip, and Sort, while one Add button marks your position, opens the map or imports, Kind now uses the same words as the list, sets you show on the map also appear under Mine, and the toolbar's Share has gone in favour of sharing a waypoint or a selection.

- Each call on the Dispatch board now says how urgent it is, what and where, how long the caller has waited and who is on it ("Nobody yet" in amber), new calls are marked New until you open them, and one toolbar holds the On duty switch, the crew count and an All / Needs crew / Mine filter.
- Every beacon now has its own address, the call in progress and each past one, so Back, a reload or a link opens it, and your past beacons are folded under the send form as "Past beacons" with a count, each showing its date.
- With no Agent connected, the Audio, Controls, In-game overlay and Position pages in Settings show what the Agent last reported and how long ago, read-only, or "———" if no Agent has been connected yet, instead of made-up values like 100% and "unbound", and a key the Agent didn't report says so.
- A Dispatch call now opens with one sentence and one button for what to do next (Take this call, then En route, On scene and Resolved), with "Acknowledge only" beside it until someone takes the call, the Spectrum steps once you're on it, and Caller gone and Hoax apart at the bottom under "Close the call".
- Your call on Beacon now leads with what is happening, such as "Help is on the way" and how many crew are coming, then where you are, with the call's code small beside its type; the friend-request steps show only while help is still coming, and the details no longer repeat the people with you or show your server.
- Every waypoint and set now has its own address, so Back, a reload, a link and search open it, and coming back from the map finds the Waypoints list with the same search, filters and scroll.
- Beacon now tells a screen reader what happens to your call as it happens, once each: when a dispatcher sees it, who is taking it, when your crew is on the way or has arrived, how it ended, each new crew message, and when Dispatch or your game PC stops or starts answering; after you send, the focus moves to your call.
- Market's Prices list has one toolbar: search, Prices or Trade from here, Filters for where to look, legal goods only and goods someone sells, and Sort, with each filter that is on shown as a chip you can remove and a live count of what the list shows.
- When the Agent goes away, Settings › Connection now says it lost the Agent and how long ago instead of "No agent found", and stops listing the addresses it used to be reachable at.
- Dispatch speaks plainly: priorities read "P1 Critical", "P2 Urgent", "P3 Routine" and "P4 Low", a call says "Same server as you" or "Another server" with the server id behind a Copy button, ships have readable names, and the thread asks crews to "Message the caller and crew".
- Cancelling a beacon now asks first, right where you pressed it, with "Keep my beacon" as the default, and the cancel button has moved up beside your call's progress and crew, away from the message box.
- A mistake in Settings now shows in red under the setting it is about and is read out once: a wrong agent address marks only the field that is wrong, and a microphone or headset that won't open says why in plain words, with a Try again button.
- A quiet microphone is no longer sent as silence: voice isolation now recognises speech at lower levels, a microphone on one input of a two-input audio interface is sent at full level instead of half, Settings › Audio can pick which channel is the microphone, and the talk bar says "No speech heard" when a transmission went out silent.
- A radio is tuned when the Radio says so: it shows "Tuning…" until Link Protocol has taken the frequency and "Not tuned" with the reason if it couldn't, a busy relay is retried instead of leaving the radio quietly on the old frequency, and starting the Agent with many radios no longer gets most of their tunes refused.
- Push-to-talk no longer cuts out mid-sentence when a mouse button or key flickers on release, opening HorizonOS again brings back the window already open instead of starting a second one, the Agent's log now says which version wrote it, and stations are asked for by name, which some stream servers require.
- The Radio no longer draws signal bars for someone it hears nothing from: the meter shows the real level once their audio arrives, and says "No audio" (and a screen reader hears it once) when Link Protocol announces a talker but sends no sound, as it does for one out of range; Settings › Audio now describes Link Protocol's range as the star system's own (about 140 Gm in Stanton) rather than 40 Gm.
- Waypoints no longer claims you have none when your account can't be read, marks only the waypoints still waiting to sync, and has a Waiting to sync filter to find them.
- When a beacon doesn't go out, Beacon now says why and what to do next, keeps what you picked with Try again and Open Radio beside it, and says it aloud to a screen reader. While sending, the Send button keeps its colour and words and shows a spinner instead of greying out, and a failed cancel says your beacon is still open.
- Every Market page now has its own address, a commodity, Trade from here and a terminal's board alike, so Back, a link or a reload opens it, Market always opens on Prices, and coming back to the list finds your search, order and place in it as you left them.
- Settings names every key as it is printed on your keyboard ("]", "Ctrl+K", "Alt+1", "Mouse 4" rather than "BracketRight" or "Ctrl+KeyK"), a screen reader and the hover say it in words, and a stick is listed by its name alone.
- Every Dispatch call now has its own address, so Back, a link or a reload opens it, and a crew member on duty gets a notice for each new call wherever they are in the app, with "Open call" taking them straight to it.
- Waypoints speak plainly: a set says whose it is and whether you can view or edit it, Mark my position names the spot after the nearest place without a note about how it was marked, "0 m up" is gone, and a failed share, invite or set change now says what went wrong and what to do.
- Market speaks more plainly: a terminal's board shows only the name you know it by, the ship hints and loading choices no longer explain where their figures come from, the footnotes about how prices are reported and how buyers refill are gone, and a failed load says what didn't load and what to do.

- Beacon now says when it can't send and what to do instead: it asks you to update HorizonOS on your game PC if that is too old for beacons, warns above the send form when Dispatch or your game PC isn't answering while still letting you try, keeps a call in progress on screen with a note that it may be out of date, and offers the radio wherever it can help.
- Voice and macro tools can now hear what happens as it happens (an alert going up or ending, which radio is selected, when you start and stop talking, your beacon being sent or answered, a call radio offered), mark a waypoint where you are, open a page in HorizonOS, cancel your beacon, and call for help or join a call radio, which always waits for you to say confirm within ten seconds and shows a message in HorizonOS naming the tool. The VoiceAttack profile knows them too: "mark a waypoint", "open the radio", "cancel my beacon", and "call for help" or "accept the call" followed by "confirm".
- When you ask a voice or macro tool for your radios, or tune one, it now tells you if a radio is still tuning or failed to tune, instead of saying it is tuned before the relay has taken it.
- AI assistants on your gaming PC, like Wingman AI, can now use HorizonOS once you turn on voice and macro control and give them a token: they can tell you where you are and read the alert and your radios, tune, select, mute and set the volume of your radios, switch the overlay, mark a waypoint, open a page and cancel your beacon, but they can never send a beacon, join a call radio or talk on your radio for you.
- Voice and macro control: a new Settings page, Integrations, turns on a local connection that lets tools on your gaming PC, like VoiceAttack or a macro pad, talk on, tune, select, mute and set the volume of your radios, read out your position, the current alert and your radios, and switch the overlay's layout, each tool with its own token you can revoke, and the same page now lists your paired devices so you can disconnect one with a click.
- HorizonOS now installs horizonos-control.exe, a small program VoiceAttack, VoiceBot or a script can run to give HorizonOS a command and get back a sentence to speak, and every release comes with a ready-made VoiceAttack profile, HorizonOS-VoiceAttack.vax, so you can ask where you are, hear the alert and your radios, select, mute and turn your radios up and down, and hide or show the overlay by voice.

- Blueprints opens a blueprint and the craft list the way Mining opens an ore, sliding over the list on a mid-size window and docking beside it on a wide one, and a blueprint opened from the craft list now says "Craft list" on its back button.
- Reading your position from the game's debug overlay now works during quantum travel, from the third read of the jump on, and picks up where you arrive as soon as you stop instead of a minute later.
- Every radio opens its own page again, including one that said "No such radio", and any radio can be removed from its strip's menu.
- Every control on the Radio is now big enough for a finger and every label easy to read, a talker's name is never cut off, the toolbar stays on one line by folding Add radio and Plans into More when it runs short of room, and an empty memory in the tune dialog says "Save here" and saves with one tap.
- The Radio shows your next and previous radio keys in its toolbar and each radio's own talk key as printed on the key ("]" rather than "BracketRight"), a screen reader now hears each change once ("Transmitting on SQUAD", "Ines_Marlowe on WING", "WING quiet", "Link Protocol down"), and a muted radio no longer says someone is talking on it.

- Pairing is harder to break into: the Agent now locks out a device that enters too many wrong codes, refuses connections from web pages that aren't HorizonOS, keeps the same code on screen while you type it, and gives each paired device its own name so `agent-cli devices` lists them and `agent-cli revoke <id>` disconnects one at once without a restart.

- The Radio has a band scope across the top that shows every channel you know on the band: your radios light up green with the talker's name while someone talks and amber while you transmit, stations show their listeners, clicking one of your radios opens it, clicking any other channel offers to tune a radio there, dragging across it tunes the selected radio, and Zoom picks the whole band or just around your radios.

- Frequencies is now its own page on the Radio, beside or over your radios, with a search, one row of kinds (Channels, Stations, Directory, Org) and Filters for Talk and listen, Listen only and Call only; each frequency has a "Tune on…" menu of your radios and "Add a radio here", and "Browse frequencies" on a radio's page tunes that radio straight away.

- Every talk radio now shows its last five minutes of talk as a lane of bars, you in amber and others in green, newest at the right, and pointing at a bar, tapping it or reaching it with the keyboard says who talked, for how long and how long ago.

- While a Starcomm Alert is being spoken, the Radio shows it once in a red banner at the top with where it is about, a link to every active alert and a Mute alerts button; the alert receiver is now an ordinary listen radio with its level and ear on its own page, and alert pop-ups on the Radio sit above the radios instead of covering them.

- Each radio is now a channel strip that says first who is talking on it and for how long (or who talked last), with its voice meter, level, ear, Mute and talk key, lying down as rows on narrower windows, and selecting one opens its own page with tuning, eight memories you can save with a tap, encryption, what was heard on it, and Move up, Move down and Remove; the Expand button is gone.

- You can now tune a radio digit by digit: point at a digit of its frequency and turn the mouse wheel, drag it up or down, or use the arrow keys, and the radio tunes once you stop; click MHz or press Enter to type a frequency instead.

- The Radio has one toolbar with Frequencies, Add radio (which asks whether you want to talk or listen and shows how many of each you have left), Plans and Log, and the "?" buttons are gone: what each half is for is now said when it is empty.

- Each radio now shows a lamp with a word for what it is doing (On air, Hearing, Playing, Quiet, Muted, Off or Not connected), power is a real On/Off switch, Mute stays pressed while the radio is silent, and spoken alerts turn on and off with the same switch.

- The Radio now speaks plainly: alerts being spoken read "Starcomm Alert", systems go by their names such as "Stanton", and channels say "Listen only", "Call only", "Anyone can hear you" or "Encrypted" instead of RX, TX and ENC.

- The Radio's talk bar now fits at every width, always says which radio and frequency your key talks on, shows ready, on air, can't talk and not connected in their own colours, warns "Not encrypted: press twice to talk" only after your first press, and alerts no longer cover it.

- When the Link Protocol voice link drops, the Radio now says "Link Protocol down · retrying" in red at the top, greys out the radios that need it with "Not connected", and stops showing anyone talking, transmitting or on air until the link is back.

- The Star Map shows a small "5.0 PTU" note in its bottom bar while the map shows 5.0 PTU data, and it goes away once the map shows the LIVE game.

- In Mining, an ore or Identify now opens beside the list on a wide window, slides over the list from 900 to 1200 pixels wide, and takes the whole screen below that, so the list stays where you left it and the ore you opened stays highlighted.

- An ore's page in Mining now lists the places where its rock is most common first, saying how common it is there, such as "Agricium rock is 28% of the ship-mineable rocks on Cellin", with "Rare" under one in ten; gems say how often a cave grows them instead of a cave count, and the two named asteroid fields go by their names.

- Each ore in Mining's list now shows what its rock scans at, how it is mined, how many bodies hold it and a "Refines into" link to the blueprints that use it, and you can star it right there.

- Mining's list has one toolbar: search, All, Ship, Hand or Vehicle, a Filters menu with Place, Tracked only and the new "Has all of" for the bodies that hold every ore you pick, a Sort menu with Scan mass, and Identify with your tracked count, while each filter shows as a chip beside how many ores match.

- An ore's page in Mining now opens with what its rock scans at and its multiples, then the bodies and fields where it has its own rock with its bands said once, and folds the places where it is only a trace under one line you can open.

- Mining's Identify opens with a large reading field ready to type in, answers in one sentence such as "Borase, three rocks (3 × 3,570).", and lists your tracked ores from the lightest rock up, saying whether they are Stanton or Nyx I rocks.

- Each ore, Identify and the bodies with all of your chosen ores now have their own address in Mining, so Back returns to where you were with the list's search, filters and place in it kept, and a link to an ore opens it.

- Mining speaks plainly: Nyx I's rocks are called Nyx I rocks, Nyx I says "Not on LIVE yet", asteroid fields read "Asteroid field" and their system, and an error says what didn't load and to try again.

- Settings › Appearance has a new Interface size, from 100% to 200%, that makes all text and controls in the HorizonOS window bigger on a large or high-resolution screen.

- On a wide screen the Radio's talk radios are wider and fill the row, three beside Listen, and a commodity's prices show where to sell it beside where to buy it from 1200px wide.

- On a very wide screen every page but the Star Map now keeps its content to a comfortable width in the middle of the window, so a blueprint opens right beside its row instead of at the far edge.

- Star the blueprints you want to craft and the new Craft list adds up every material they need, with where to mine each one, and it is the same list on every screen paired with your game PC.

- Mission titles on a blueprint's page read as the game shows them where the game's own data fills them in, and the words that stand in for the rest are more fitting, such as "a rank" or "a ship".

- When you open the Blueprints list from Mining for one material, each blueprint now shows how much of it it needs, such as 4.28 SCU or 2 units.

- On a wide screen a blueprint now opens beside the Blueprints list instead of in its place, and on a tablet its recipe fits without scrolling sideways.

- Each row of the Blueprints list now says who hands the blueprint out and your odds, such as "Contracts · Headhunters, 1 in 7 rewards", and the blueprint's page leads with the same way.

- A blueprint now opens on the answer: whether you have it and the best way to get it in one sentence, with its missions under it, then the recipe with its craft time and total amount.

- The Blueprints list is easier to scan: each row shows one held mark, what the blueprint is, the best way to earn it and its craft time, says what it makes only when that differs from its name, and each name is a link that works with a keyboard and a screen reader.

- The Blueprints list has one toolbar: search with a clear button, Held, a Filters menu for how to earn it and the category, and a Sort menu, with every active filter shown as a chip you can remove.

- Each blueprint now has its own address, so Back returns to the list with your filters and place in it kept, and a link to a blueprint opens it.

- Blueprints read as plain words: mission titles say "at a location" instead of showing a code, nothing shows an internal name, and the notes about where the data comes from are gone.

- Blueprint recipes show how ingredient quality moves each stat as a percentage, such as −40% to +40%, instead of a raw factor, and item counts like ×10 no longer lose their last zero.

- The Star Map's body details and overlays no longer carry notes about where their data comes from.

- Nyx I's detailed map tiles load again when you zoom in.

- Fewer overlapping names at every zoom: region names, your position and place names no longer print over each other, and All shows every name that fits.

- See Nyx I's biomes on the map: a new overlay in Layers.

- The map's toolbar is the same in every view, labels and zoom have their own places, and search works in System and Body too.

- Settlements show as one marker with a count. Select one to see every place in it.

- Reading your position from the game's debug overlay now succeeds far more often: minus signs the text reader misreads are taken from the picture instead, and the overlay's lines are found behind busier scenery.

- While HorizonOS reads your position from the game's debug overlay, its own in-game panels keep out of the top-right corner (anything you put there shows at the bottom right instead), so they no longer hide the text it reads.

- New in Settings › Position, off by default: HorizonOS can read your position every 5 or 10 seconds from the game's own debug overlay (type r_displayinfo 1 in the game console), so you no longer have to type /showlocation, and a status line says when it last read and why a read was refused.

- Map layers are simpler: one colour overlay at a time, with its legend.

- Place names on the Star Map are readable on any ground, region outlines are visible, and coordinates moved from under every name to the place card and the marker's tooltip.

- Stations and outposts in the System and Body views say what they are instead of a code.

- The System view no longer shows your position in a system you are not in.

- With the scanner reader turned on, reading the mass while you mine now takes one processor core for a moment instead of all of them, so it costs far less of the processor the game is using.

- On a wide screen the map's details now sit in a panel docked beside the map, with what you selected, where you are, your destination and the body in one place, so nothing covers the map's controls any more.

- On a tablet the details are a sheet under the map: its first height shows the name and the six facts, and one tap opens it to Route here, Mark and Contracts buttons with the body's sections one at a time.

- The map's body card is rebuilt to be read at a glance: six facts at the top (air temperature, pressure, oxygen, law, sites and weather), then Environment, Ores, Life, Regions and Contracts sections that each say what they hold while folded and stay open or closed as you left them.

- A body's air is now a bar with every gas listed by its full name and formula, such as Nyx I's 78.09% nitrogen, with a note when the game's shares do not add up to the whole air.

- Nyx I's climate ranges are now shown, -10 to 40 for temperature and 0 to 2,500 for rainfall, marked "no unit" because the game files do not state one.

- Ores on a body are a table you can sort by density, name or rock mass, with the Mining star to track one, and Nyx I's plants are grouped by the habitats they grow in.

- Creatures, plants and terrain read as names rather than game file names, such as "Marok · birds, forest" and "Salix (dead)".

- A body's contracts can be filtered by type and to legal ones only, with contracts that share a title folded into one line and illegal ones marked.

- Nyx I's regions are listed by sector, with each one's faction and number of sites.

- HorizonOS now recognises the Nyx I place you have landed at from the game log, such as Rider's Capital, once Atlas carries those places' ids, and Stanton's few places whose game names hold a space or an apostrophe, such as the security posts on Cellin, so the Radio and the map know where you are without /showlocation.

- The map's legend and status no longer print over each other: every view has one bar along the bottom with the status on the left and a Legend button on the right, the legend opens as a panel above it, and how to drive the map is behind the bar's "?".

- Place names on the map no longer hide under the toolbar, the zoom buttons or the legend.

- The Filters button and the map's status now agree on how many places are hidden, and a place is counted once, so Nyx I no longer claims to hide more places than it has.

- When the Mining list can't load, it now has a Try again button, as an ore's page already did.
- HorizonOS understands the date-based version numbers it is moving to (such as 2026.11.23-ptb), so the update prompts and the Agent's own update check keep offering the newest build when the numbering changes.
- Versions are now the date of the build: PTBs are numbered like 2026.11.23-ptb (a second build that day is 2026.11.23-ptb.2) and stables like 2026.11.25. A window older than this build may not say when its Agent is newer; Settings › About still offers the update.
- On Windows, an update now downloads straight to disk and picks up where it left off if the connection drops, a stalled download no longer hangs, and the window and the Agent share one download and one check of its signature.
- An update you chose to install now waits while Star Citizen is running or a radio is transmitting, says so in the window and the tray, and installs by itself once you're done; the update window still has Install anyway.
- Update the Agent from another device now asks on the game PC first ("Laptop asked to update HorizonOS"), which you can answer with Install or put off, and the request lapses after ten minutes.
- An update is only installed when its signature covers the exact version and channel it was offered as, so an older build can never be passed off as a newer one.
- PTBs are no longer built automatically every morning: each one comes out when it's ready.

## 0.3.0-ptb.72 — 2026-11-20

- The map's place and body cards list the contracts offered there, such as Nyx I's 503, with who gives each, its board, the standing it asks, what it pays when the game says and whether it is illegal; tap one for its briefing, and switch on unreleased contracts if you want to see those too.

- The map's place and body cards now name the law that holds them, with its armistice law where it has one; Nyx I and every place on it read Ungoverned.

- The map's body card says what weather a planet can have, such as Nyx I's snow and rain, clouds and lightning that strikes the ground, as the game files describe it; it is never a forecast.

- The surface map reads each body's HD tiles with the game build they were cut from, so Nyx I's 5.0 tiles sit beside the others once published and are never drawn over a basemap of another build, and a body whose HD tiles are missing keeps its standard map without asking for them again on every move.

- Nyx I carries a small "5.0 PTU" mark beside its name on the map, its body card, the universe list and an ore's page, because its places, rocks and life come from the Star Citizen 5.0 test build while the rest of the map is the live game.

- The map's body card now lists what lives on Nyx I, its 28 plants and 4 creatures with how many of each roam together; its climate ranges wait until the game's units for them are confirmed.

- Mining knows Star Citizen 5.0's rocks on Nyx I, which scan at half their 4.x twins' mass: an ore's page lists the rock on each soil or rock type it grows on with its density and size, the header gives both masses, the map's body card shows Nyx I's own, and Identify and the overlay's FOUND match a reading against the masses of the planet of your last /showlocation, showing both until you have one.

- Nyx I's regions now show on the surface map as circles with their names, sectors at any zoom and clusters as you zoom in (Layers, Regions); search lists a site's region and finds sites by their region's name; and places that share a name are told apart by their region instead of their code, in Command's titles, search and the map card, wherever the region tells them apart.

- A Star Citizen 5.0 site on Nyx I now has its own section on the map card: what it is and how big, its region, who holds it, whether it is a green zone and its rules, whether the game's starmap shows it, and its landing pads, medical beds, keycard doors by level, careerboards and turrets; the Unnamed sites switch and the "no quantum marker" line now follow the game's own starmap for these sites.

- Nyx I's surface map now has a basemap of its own, its land, sea and relief from the Star Citizen 5.0 game files, with the height and water overlays, instead of a bare grid.

- A body's air on the map's body card now reads each gas's share of the atmosphere as Atlas states it, so Nyx I's mix shows correctly and a thin trace such as Yela's oxygen is no longer shown as pure oxygen.

- Mining's Identify sheet keeps every ore you track when the list is narrowed to a body that has none of them, such as Nyx I, instead of saying nothing is tracked.

- When a scan reading fits two tracked ores, Identify and the overlay's FOUND now name both, such as "Quartz or Tin", and ask you to check the composition, instead of the overlay naming whichever ore you starred first.

- The surface map now opens on a body's hubs and named places: sites with no quantum marker and a name many others share, such as Nyx I's Remote Locations and Campsites, sit behind one Unnamed sites switch in the filter, and still show when you search for, select or route to one.

- A place with no quantum marker says so on its card, with the nearest place that has one and how far, or the orbital marker when the body has none, and the route strip quantum-travels you there before the last stretch.

- A planet with many places in orbit, such as Nyx I with its terraformer platforms and ship graveyards, now shows one line per kind in the System view, which opens the planet, and labels each crowded kind once in the planet's own view instead of burying it in overlapping names.

- Command tells apart places that share a name, such as Nyx I's hundreds of Remote Locations and Campsites: each is offered as its own command with the place's code after the name, a recent route goes back to the exact place it went to, and a place with a quantum marker comes first when two match equally.

- Search results and the map's place card show the same code for a place whose name is shared on its body, and search no longer hides a place from Atlas just because a different place with the same name is loaded.

- On a crowded body such as Nyx I, zooming into a region of the surface map now shows that region's places; the map used to draw the same few hundred markers wherever you looked, and a search now draws the matches in view and says how many are elsewhere.

- Nyx I's terraformer platforms are drawn and filtered as stations, and its meteorite sites as natural features alongside caves and wildlife areas, instead of as unclassified places.

## 0.3.0-ptb.71 — 2026-11-19

- You are no longer signed out of UCI a couple of hours in, or right after an update; several parts of HorizonOS renewing your sign-in at the same moment no longer cancel each other, and being rate limited by UCI no longer ends your session.

- A keybinding on a numpad key now fires whatever Num Lock is doing, so Shift with a numpad number works as a hotkey instead of acting like End, Home or an arrow key, and the arrow and navigation keys no longer fire bindings meant for the numpad.

## 0.3.0-ptb.70 — 2026-10-21

- On Linux with Wayland, the overlay now opens on the screen at the corner of your screen layout, usually your main one, instead of whichever screen the desktop picked. Choosing a screen in Settings still wins.

- The Linux AppImage now carries the agent, so opening HorizonOS on the machine that runs Star Citizen starts the agent for you instead of needing it launched by hand.

- On Linux, HorizonOS now keeps its settings, sign-in and logs in ~/.config/horizonos/ instead of ~/.config/agent/. The first run of this build moves your existing folder across, so nothing needs setting up again.

## 0.3.0-ptb.69 — 2026-10-21

- On Linux, first-run setup no longer suggests the Windows path to Game.log: it looks for your Star Citizen Wine or Proton prefix (Lutris, Heroic, Steam or a plain Wine prefix) and suggests that, or asks you to type one if it finds none.
- Setup that cannot ask you a question, because HorizonOS was opened without a terminal, now stops with a message instead of quietly saving a path you never saw.

## 0.3.0-ptb.68 — 2026-10-19

- HorizonOS now knows where you are when you land or dock, without running /showlocation: the top bar names the station, city or outpost the game log says you are at, and the Radio gets a position to work from at once.
- A position from the game log is the place's, not yours, so it is shown by name and never offered as a spot to mark, report or calibrate with; /showlocation always wins, and a /showlocation reading more than ten minutes old is replaced by the place the log names.
- When you take off, the position from the log goes away, since the log says nothing about where you are in flight.

## 0.3.0-ptb.67 — 2026-10-16

- If your organization has its own band on Link, you can now talk and listen on it. Your organization's channels show up in the Radio's frequency list under an **Org** filter with the organization's name, and your organization's own list of frequencies appears there too. It follows what your organization sets up in Stratax, so a change to your rank or membership there takes effect within minutes, and nothing changes for players whose organization has no band.
- Other players now see your verified RSI handle (or your UCI username if you have not verified one) when you talk on the radio, instead of "unknown" whenever the game had not yet shown your name in its log.
- On a radio with a passphrase, you now see the names of the players talking on it, instead of "unknown", when you have the right passphrase.

## 0.3.0-ptb.66 — 2026-10-15

- When HorizonOS or the Agent cannot reach the update server at launch, it now tries again after a minute (then two, four, up to fifteen) instead of staying silent for hours, so the update notice no longer goes missing after one bad moment on the network.

## 0.3.0-ptb.65 — 2026-10-15

- Opening HorizonOS on a PC that also has HorizonOS Agent installed now starts the Agent for you and connects to it, instead of asking you to pick an agent that is not running.

## 0.3.0-ptb.64 — 2026-10-12

- HorizonOS now comes as a Linux AppImage too, built from the same tag as the Windows installer with every release, so both always have the same version and the same notes. It is the window only: it pairs with the agent running on your game PC, and updates itself from the same feed.

## 0.3.0-ptb.63 — 2026-10-11

- Reset everything in Settings now really resets: waypoints, radios, pins, shortcuts and the Market and Mining filters are gone after it reloads, where before most of them came straight back. Your agent address and pairing stay. It, Sign out and Clear log now ask once before they act.
- Switching push-to-talk between hold and toggle no longer strips a key combination such as Ctrl+K down to the plain key. The Radio page's transmit bar now follows the mode you picked in Settings instead of always holding.
- Settings no longer lists three switches that did nothing: Reconnect automatically, Crowd layer refresh and Sharing.
- The note at the foot of Settings now says whether a page is saved on this device or on the game PC.
- Settings has a new layout: a title bar with a search box that jumps straight to a setting, a page for each area (Connection, Audio, Radio, Controls, In-game overlay, Star Map, Crowd data, Appearance, Account & stored data, About), and settings grouped in panels like the other pages. Each page has its own address, so Back and a reload stay where you were.
- On the Audio, Controls and In-game overlay pages, controls are properly greyed out with a note and a Find an agent button when no agent is connected, instead of showing "———" switches that do nothing. A change you make shows "Saving…" until the game PC confirms it, and says so if it doesn't.
- Settings switches are real on/off switches that screen readers name after the setting, and sliders are named too. Longer explanations moved behind a ? beside the setting's name. A setting you have changed on the Radio, Star Map, Crowd data and Appearance pages shows a Reset button that puts it back.
- The overlay layout and the status colours are now drop-down lists, so more of either fits. The agent address checks what you typed and tells you what's wrong next to the field instead of in a pop-up.
- You can bind a key to a lot more, on the new Controls page of Settings: push-to-talk or selecting each of your ten radios, muting the active radio or all of them, turning the active radio up or down, the previous overlay layout, showing or hiding each overlay panel, the next overlay colour, clearing your destination, undoing Command's last change, and joining a call radio in one press. The keys sit in groups, and the ten-radio keys start folded. They need an agent that has been updated.
- A key for one radio's push-to-talk follows the same hold or toggle setting as the main push-to-talk key.
- You can bind a button or hat on a joystick or HOTAS grip, such as a VKB or Virpil, to any of those actions, push-to-talk included. On Settings › Controls press Bind stick beside an action, then press the button on the stick; it counts down ten seconds and works with the stick plugged into the game PC, whichever device you are using HorizonOS on. It needs an agent that has been updated.
- Controls lists the sticks the game PC can see, with a note on remapping tools: JoyToKey and AntiMicroX already work through the keys, a Joystick Gremlin vJoy device binds like any other, and HidHide needs agent-cli.exe and desktop.exe allowed.
- Binding a key or stick button that another action already uses now asks first, and Move it here takes it from the other action. Before, the same key would have fired both.

## 0.3.0-ptb.62 — 2026-10-07

- When a responder takes your Beacon call, or you take one as crew, HorizonOS offers a private encrypted radio for that call. Join it from the call, or press your Send beacon key twice in the game: it becomes your active radio, shows as CALL on the Radio page with its frequency and key locked, and goes when the call ends, putting back the radio it replaced if all ten were in use.

## 0.3.0-ptb.61 — 2026-10-06

- Screen readers now name each drop-down list in Settings after the setting it changes, such as Livery or Screen, instead of reading an unnamed list.
- The in-game overlay's Comms panel names each radio as you named it on the Radio page, or RADIO 1, RADIO 2 for one you never named, instead of R0, R1.

## 0.3.0-ptb.60 — 2026-10-01

- HorizonOS behaves like an app rather than a web page. The mouse's back and forward side buttons (and Alt+Left/Right) no longer page back through the surfaces you visited. Dragging across the window or pressing Ctrl+A no longer highlights labels and panels; text fields and share codes are still selectable. On Windows, right-clicking no longer opens the browser's Back/Refresh/Print menu, and browser shortcuts such as F5, Ctrl+P and Ctrl+Shift+I do nothing.
- Drag a radio by its title bar to put it where you want it among your Talk or Listen radios, with the mouse, by touch or from the keyboard (focus the title bar, Space, the arrow keys, Space). The Agent keeps the order, so every device you use shows it, and next/previous radio goes through your radios in that order.
- The Radio page's Talk and Listen headings no longer carry a line of explanation; hover or focus the ? beside each to read it.
- The frequency list includes a Directory of public frequencies the Apex Starcomm operators recommend, such as trade and mining nets, each with where it's used and a short note on hover. It's a list of names only: a reserved channel's own rules always show instead of a directory entry on the same frequency.
- The tune dialog has two views: Manual, for typing a frequency, and Browse, which lists every frequency HorizonOS knows (stations, reserved channels, your plans, presets and recent frequencies) in one list. A Listen radio opens on Browse and a Talk radio on Manual, and each remembers the view you last used.
- A Frequencies button on the Radio page opens the same list before you choose a radio: pick a frequency and HorizonOS tunes the one radio that can take it, asks which when several can, or offers to add one when none can.
- A long frequency list gets a search box (name, frequency or system) and filters for stations, reserved channels and your own; with one match left, Enter tunes it.
- Stations show their logo: on the station's radio, beside its name, listener count and Website button, and in the tune dialog's Stations list. A station without a logo, or one whose image won't load, shows its initials instead.

## 0.3.0-ptb.59 — 2026-09-30

- Beacon lists your past beacons under the send form; open one to see how it went, who came, and its thread.
- After "Send another beacon", Beacon stays on the send form when you come back to it, instead of showing the finished call again.
- A beacon that ended any way but resolved now says how it ended, instead of showing every step as done.
- Dispatch shows the caller's record on a call: how many of their past calls were resolved, cancelled or hoaxes, in amber when there was a hoax. On your own call, it shows your handle and your own record.

## 0.3.0-ptb.58 — 2026-09-30

- HorizonOS now hears about a new version within minutes of its release, instead of up to six hours later, including on a laptop or tablet PC that runs HorizonOS without the Agent.
- Using two PCs: when HorizonOS Agent on your gaming PC is on a newer version than HorizonOS, a message offers to update HorizonOS in one click. When the Agent is the one behind, or has an update waiting, HorizonOS offers to update the Agent from where you are, and the Agent reconnects by itself once it's done.
- Settings, About now shows the version of HorizonOS you're running instead of "unversioned".

## 0.3.0-ptb.57 — 2026-09-30

- Waypoint sets you follow now update on their own: when someone adds, removes, renames or deletes a waypoint in them, or you are let into or out of a set, the Waypoints page and the map show it within a second. If the notification service can't be reached, the Waypoints page checks your sets every minute while it is open.
- Beacon and Dispatch now update the moment something changes, instead of up to 10 seconds later: your beacon when crew acknowledge, claim or message it, and the board, while you are on duty, when a call comes in or moves. If the notification service can't be reached, HorizonOS goes back to checking every 10 seconds.
- When a new build comes out, HorizonOS notices within about ten minutes instead of up to six hours, so the update offer appears sooner. Installing is still always your click.
- Starcomm Alerts now reach you the moment they are sent, instead of up to 15 seconds later, and a withdrawn alert disappears just as fast. If the alert service can't be reached, HorizonOS quietly goes back to checking every 15 seconds.

## 0.3.0-ptb.56 — 2026-09-30

- Installer: an update now closes HorizonOS Agent as well as HorizonOS before it replaces anything, instead of stopping halfway with a Retry box. If one of them can't be closed (for example, it was started as administrator), Setup says so and waits for you to quit it and choose Retry, or to cancel with nothing changed.
- When a new version is ready, HorizonOS now says so inside the app, not only in a Windows notification: a message at the bottom of the window, with Update… taking you to Settings, About, to install it. Close it and it waits until the next time you open HorizonOS; a Starcomm Alert on screen goes first.
- Installer: the progress bar moves with the work and ends full.
- Downloads: releases no longer include a separate agent-cli.exe. The installer is the one download; choose HorizonOS Agent in it to install the Agent.
- Installer: Setup remembers whether you installed HorizonOS, HorizonOS Agent or both. Updates now install only those, so a PC with HorizonOS alone no longer gets the Agent added and started after an update, and running Setup again starts from your current choice. Unchecking one there removes its files and shortcuts.
- Installer: the last page now offers to start HorizonOS Agent and to create its desktop shortcut, next to the same two options for HorizonOS, showing only the ones for what you installed. With HorizonOS installed on its own, the page explains that HorizonOS needs the Agent running on the PC you play on.

## 0.3.0-ptb.55 — 2026-09-27

- Keybinds: a key bound on its own and the same key with a modifier bound to another action now fire one action each. Pressing Ctrl+K used to trigger both K and Ctrl+K; a plain key still works while you hold a modifier the game uses, such as Shift to sprint, unless that exact combination is bound to something else.
- Mining: the agent can now read the mass on your ship's scanner straight off the screen and light up the starred ore it matches in the overlay's Mining module, with the cluster size. It is off unless you turn it on (docs/vision.md), looks at the monitor the way a screen recorder does, and keeps nothing but the number.

## 0.3.0-ptb.54 — 2026-09-27

- Radio: the Gate slider is gone. It cut the quiet half of everyone's words unless you set it to zero, and there was nothing else for it to cut: your radios now play what the other player sent, at their volume.

## 0.3.0-ptb.53 — 2026-09-27

- Unplugging your headset and plugging it back in no longer leaves the Radio silent: HorizonOS switches back to it within a couple of seconds, and follows Windows when you change the default device.

## 0.3.0-ptb.52 — 2026-09-27

- New Beacon page: when you need help (medical, rescue, refuel, repair, combat, escort or anything else), pick it and send. HorizonOS tells Dispatch your system, where you are and your server, so there is nothing to type. The page then tracks your call from received to on scene, shows your crew's RSI handles to add on Spectrum, and has a thread to talk to them. Add details or cancel at any time.
- New Dispatch page for granted dispatchers and responders: go on duty to see every open call, most urgent first, then acknowledge, take a call, mark yourself en route or on scene, and close it. The caller's handle is one click from Spectrum.
- New Dispatch overlay module, on by default and silent until it matters: it shows your open beacon and how your crew is doing, or, on duty, the newest call. When your ship is destroyed it offers a rescue beacon for 30 seconds.
- New Send beacon key in Settings, Keybindings: press it in game and the overlay asks, press again within 10 seconds and a rescue beacon goes out, with no need to leave the game. While the overlay is offering a rescue after a ship loss, one press sends it.
- HorizonOS now asks UCI for your verified RSI handle when you sign in, so your crew can find you. If you signed in before this, Beacon offers to sign you in again; your beacon goes out either way.

## 0.3.0-ptb.51 — 2026-09-26

- Command's suggestions now read as the command itself: "mute GUARD", "livery follow", "route Lorville", "track Iron". What you see is what Enter runs and what Tab fills in; the line under it explains. Typing stays free: "liver" lists every livery command, "take me to lorv" finds "route Lorville", "silence 1" finds "mute RADIO 1", and a bare name offers its main command. Radios go by the name on the Radio page, so "mute 1" is "mute RADIO 1".
- Command controls your radios by the names you gave them: "mute Guard" silences one and keeps it tuned, "unmute Guard" brings it back at its volume, "turn off Guard" and "turn on Guard" switch it without losing its frequency, and "volume Guard 60" sets its volume. "tune Guard 121.5" and "radio Guard" take names too. Each can be undone for half a minute.
- Each radio has a Mute button next to its power switch.
- Your radios now live on the game PC's agent: after the agent restarts they come back tuned by themselves, and a radio switched off or muted from Command stays that way on every interface. The first time an interface connects, the radios it had set up are added to the agent's list.
- Command takes its suggestions' own wording: typing "Wear the drake livery", "Switch to the Mining layout", "Hide the Comms panel" or "Tune radio 1 to 121.5 MHz" as written now runs it, and "wear drake" works too.
- On Windows, Command now takes the keyboard from the game when it opens instead of saying Windows kept it there, as long as its key is a Ctrl, Alt or Shift combination or one of F13-F24. That key is then reserved on the whole PC while HorizonOS runs, and the game never sees it.
- Command tracks ores: "track Iron" (or just "iron") stars it for the Mining panel, and "untrack Iron" or "stop tracking Iron" takes it off. Undo works for half a minute.
- Your tracked ores now live on the agent, so a star set in Command, on the Mining page or on another computer's interface is the same everywhere. The first time an interface connects, the ores it had starred are added to the agent's list, so nothing you starred before is lost.
- Command understands far more: it forgives typos ("lovrille" still finds Lorville), matches letters in order ("lgat" finds Lorville Gates), and highlights the letters that matched.
- Command greys in the rest of the top suggestion as you type; press → or Tab to take it.
- Every Command verb now suggests what can follow it: "layout" lists your layouts, "tune" your radios and recent frequencies, "livery" every livery, "hide" and "show" every panel, and "route" your recent destinations.
- Command takes plain phrasing too: "take me to Levski", "set route to Area18", "switch to Mining", "clear the route". Type "?" or "help" to see every command with an example.
- On Windows, key bindings that use Ctrl, Shift or Alt (Ctrl+K for Command, say) now work, as does binding Ctrl, Shift or Alt on its own; before, they never fired.
- A Mining panel in the overlay shows the ores you starred on the Mining page, with the scan mass of each one's rock at ×1 to ×6 in columns, so a reading on your scanner names its rock without leaving the game. Ores found on the body you're on are green. It's on in the Mining layout.
- Command: bind a key in Keybindings and press it in the game to open a bar over it. Type a place to route to it, "tune 121.5" or "tune 2 121.5" to tune a radio, "radio 2" to make it active, "layout Mining", "hide comms" or "livery drake"; Enter runs the top result and Esc closes.
- Command remembers your last five commands and shows them, or a few examples, when you open it. What it changes can be undone from it for half a minute.
- While Command is open, your push-to-talk and other keys do nothing, so typing can never key a radio, and a transmission that was on when you opened it ends.
- The in-game overlay is now a set of panels you can each switch on or off and place in any of six positions: the four corners and the top and bottom centers.
- Overlay layouts: Flying, Mining and Comms each remember their own panels, and Settings or a key of your choice switches between them.
- A key of your choice hides the whole overlay and shows it again; a critical Starcomm Alert still shows while it is hidden.
- The overlay wears your interface's livery, or one you pick for it alone in Settings.
- Starcomm Alert has its own overlay panel, with a colored edge for how serious it is and when it ends.
- The overlay uses the interface's typefaces, and its panels are easier to read over bright scenery.
- The navigation panel only shows while you have a destination, instead of saying there is none.
- A Comms panel in the overlay shows your active radio and frequency, lights up while you transmit, and names who is talking on any of your radios.
- A Position panel shows where your last /showlocation put you: the nearest place, its body and how far away it is.
- A Notices panel shows a line for a few seconds when you earn a blueprint, a radio is refused, Link Protocol drops or comes back, or you switch layouts.
- Push-to-talk and the next and previous radio keys now all work when they are bound to keyboard keys at the same time; before, on Windows only the last one set would respond.

## 0.3.0-ptb.50 — 2026-09-26

- Talk and Listen have their own limits, set by Link Protocol: up to 10 radios to talk on, 2 to listen on, and the Starcomm Alert receiver, so stations and nets you only monitor never take a radio you talk on. Each zone shows its own count and has its own Add button.
- A Listen radio can monitor any frequency, not only stations and listen-only channels, and never transmits: it can't be made active, next/previous radio skips it, and Link Protocol refuses it too.
- The tune dialog shows what fits the radio: a Talk radio lists the channels you can transmit on and your plans' channels; a Listen radio lists stations and every channel you can hear.
- Stations show how many players are listening, and a Website button when the station has one, which opens in your browser.
- Plans are for Talk radios: Share plan offers your Talk radios, and Import plan sets up Talk radios.
- Share a channel plan: Share plan on the Radio turns the radios you pick into a plan with a name and an HZN-XXXX-XXXX code, for your org's members to set their radios up for an event. Encrypted channels share their key's name only, never the passphrase. Share plan lists your codes so you can revoke one.
- Import plan takes a plan's code, shows its channels, and lets you place each on a new radio, over one of yours, or skip it before anything is tuned. A channel that is encrypted asks for its passphrase on its radio (SET KEY), and a reserved channel follows the relay if it has moved.
- Channels from plans you have imported are listed in the tune dialog, so any radio is one tap from an operation's nets.
- A plan's code pasted into the Waypoints page's Import takes you to the Radio to set it up; plan and waypoint codes share one format.
- Starcomm Alert has a place at the top of the Radio's Listen column: the same alerts the status bar lists, with their time left and Show on map, and nothing to set up to hear them.
- Starcomm Alerts spoken on Emergency Broadcast are heard on their own receiver, which uses one of your ten radios and can be muted, with its own volume and ear, while the text alerts keep coming. A radio you had already tuned to Emergency Broadcast becomes that receiver instead of being doubled.
- While an alert is being spoken the Radio shows ON AIR and the alert's text beside it, and each alert says whether it was spoken.
- Stations turn down while Emergency Broadcast is speaking and come back up after, so music never talks over an emergency.
- The Radio page is split in two: Talk holds the radios you can transmit on, with the push-to-talk bar under them, and Listen holds stations and channels you can only hear. On a narrower screen Listen follows Talk.
- Radios in Talk fill the room Talk has, so opening the log or the Listen column no longer squeezes them into too many columns.
- Each radio now shows only the controls that work for it: a station is a now-playing card with volume and ear, a channel you can only listen to has no presets or transmit button, and a call-only radio says you won't hear replies.
- A radio that's switched off shrinks to its frequency and a Power on button.
- Expand on a radio replaces the one-, two- and three-column width buttons: it shows a larger readout and that radio's own traffic log.
- The tune dialog now changes nothing until you press Apply, which sets frequency, name, encryption and receive mode together; picking a preset, a recent frequency, a channel or a station still tunes straight away.
- Stations have their own list in the tune dialog, apart from the reserved channels.
- Channels you can only listen to are marked LISTEN ONLY instead of RX ONLY.
- The Radio header no longer shows the online, encrypted and receiving counts.
- Stations and channels you can only listen to no longer offer Set active, and next/previous radio skips them, so push-to-talk always lands on a radio you can talk on.
- If the radio you talk on becomes one you can't (a station, a channel you may only hear, or switched off), HorizonOS moves you to the next radio you can talk on and tells you.
- The push-to-talk bar shows the key you actually bound, and offers Bind a key when there isn't one, instead of always saying Space.
- Radios no longer show "0 on net · age unknown", and the tune dialog no longer shows an empty channel directory: nothing reports who is on a channel yet.
- The transmission log records how long you really talked, including when you pressed your push-to-talk key on the game PC.
- New radios open in the ear you chose under Settings › Radio.
- Making a radio panel wider no longer stops you adding radios.
- On a narrow screen the Log button is hidden, since there is no room to show the log.

## 0.3.0-ptb.49 — 2026-09-26

- When Link refuses your sign-in, HorizonOS now waits longer between retries and asks for a fresh token each time, instead of retrying several times a second with the same one.
- Starcomm Alerts in the System and Body views too: the same double ring marks the place, moon, planet, Lagrange point or star an alert is about, bodies say how many alerts they carry ("2 ALERTS"), a banner at the top of the System view shows alerts for the whole system, and a body's card lists its alerts even when folded.
- Starcomm Alerts are on the surface map: a double ring and a "!" mark the place an alert is about, in red for critical and amber for advisory, and the place stays on the map even if its kind is filtered out. Select it to read the alert and how long it has left. Filter has an Alerts switch, which is on every time you start, and the legend explains the mark.
- Show on map on a Starcomm Alert now opens the body or the whole system the alert is about, not only a single place, and the map's own "View on map" links no longer land before the system has finished loading.
- On the surface map, hostile stations, rest stops and asteroid bases now carry the same red ring as other hostile places, and a selected one shows its selection ring; both used to be missing on that marker shape.
- Starcomm Alerts: when an emergency alert goes out for the system you're in, HorizonOS shows it within about 15 seconds and keeps it on screen until you dismiss it or it expires, with a Show on map button when it names a place. You get it even when you're not signed in.
- The status bar shows how many alerts are live ("2 ALERTS"), red when one is critical for your system. Click it for the list, each with its time left and a way to the map.
- With the in-game overlay on, the most severe alert for your system sits at the top of the panel with its countdown, whether or not you have a destination.
- Alerts count down correctly even if your computer's clock is wrong.

## 0.3.0-ptb.48 — 2026-09-25

- Share waypoints by code: Share makes an HZN-XXXX-XXXX code for the waypoints on screen, and whoever enters it under Import gets their own copy — later edits on either side stay on that side. Share lists your codes so you can revoke one.
- Import takes a share code (showing what's in it before anything is added), a set invite, or a file exported from HorizonOS, so an export can finally be brought back in.
- Sets: a named group of waypoints that others follow live. Make one under Sets on the Waypoints page, add waypoints to it from Select, and invite people by Atlas username or with an invite they paste under Import — as viewers, or as editors who can add their own. Everyone in a set sees its waypoints as they are now, on the list and on the map, can route to them, and can copy one into their own.
- Propose one of your waypoints as a place for everyone: Propose as a place on the waypoint (in the list or on its map card) opens the new-place form already filled in with its name, kind and note, and places it exactly where the waypoint is — no need to stand there and run /showlocation. It goes to review like any other proposal.
- Waypoints can say what kind of place they are — a cave, a wreck, an outpost — using the same kinds the map uses for locations. Set it when you edit a waypoint, filter the Waypoints page by it, and see it on the map: a waypoint with a kind takes that kind's shape, filled in so it still reads as yours.
- The map's Filters can hide your own waypoints by kind; the one you've selected or are routing to always stays visible.
- Add waypoint on a location now starts the waypoint with that location's name and kind.
- You can route to your own waypoints: Route to on any waypoint, in the list or on the map, and the in-game overlay guides you there the same way it does to a location. A waypoint that only exists on this device is synced first.
- Map on a waypoint now opens the Star Map centered on it and zoomed in, with the waypoint highlighted and its card open, and Back to Waypoints returns you to the list.
- Tapping one of your waypoints on the map opens its card, with Route to, Edit and Close, instead of doing nothing.
- A waypoint found with search opens on the map, like a location does.
- The map no longer says "Nothing shows at this zoom" while your waypoints are on screen.
- The Waypoints page has been rebuilt to match Mining and Blueprints: search your waypoints by name or note, narrow them to a system, planet or moon, and see them grouped by where they are, or sorted by most recent or by name.
- Tap a waypoint to open it in place: its full note, where it is, and Show on map, Edit, Share and Delete. Map on every row jumps straight to it.
- Select several waypoints to share or delete them together.
- Share hands over the waypoints you're looking at, as a file or as text, and says plainly that share codes aren't available yet; the share-code box that could never work is gone.
- Mark my position can always be pressed; without a position it tells you what to do instead of sitting greyed out.
- Waypoints on a planet or moon whose system hadn't loaded yet now load it themselves, so every row names its place.
- Editing a waypoint while your account can't be reached no longer makes a second copy of it the next time you sync; the edit waits and Sync now sends it.
- Waypoints you edit or delete on another device now change here too, and every waypoint loads, not just the first 100.
- A waypoint deleted while your account couldn't be reached stays deleted, and the next sync finishes the job instead of bringing it back.
- A waypoint saved before its planet or moon had loaded shows up on the map once that system loads, instead of staying blank for good.
- Deep-space waypoints read "Deep space" and their system instead of a made-up 0°, 0°, and every waypoint shows when it was last edited and how high it was marked.
- If your waypoints can't be read from your account, the Waypoints page says so and offers Try again, instead of quietly showing only what this device has.

## 0.3.0-ptb.47 — 2026-09-25

- The radio plays Link Protocol's stations: tune one from the reserved channels list, marked STATION, and HorizonOS plays its music in stereo on that radio, with the song that's on and your usual volume and ear. There is nothing to transmit on a station, so the push-to-talk bar says it's listen only.

## 0.3.0-ptb.46 — 2026-09-25

- The radio keeps up when Link Protocol's reserved channels change while you're connected: a channel that is removed stops showing RX ONLY on a radio still tuned to it, and newer relay settings no longer make the radio forget the channel list.

## 0.3.0-ptb.45 — 2026-09-25

- The radio knows about Link Protocol's reserved channels. A radio tuned to one shows the channel's name, plus RX ONLY when you can listen but not transmit there, and the push-to-talk bar says so instead of keying a microphone the relay would ignore.
- If Link Protocol refuses a tune or a transmission on a reserved channel, the radio goes back to where it was and says which role the channel needs, instead of showing a frequency or a TRANSMITTING state that isn't real.
- Frequencies go in 0.1 MHz steps (243.4, not 243.451), so you and your wing can't end up a digit apart on two silent channels. The tune dialog accepts any of them from 30 to 1000 MHz; it used to stop at 512 MHz.
- The radio follows Link Protocol's own settings — the band, the step, how many radios you can run — instead of carrying its own copy.
- The tune dialog lists Link Protocol's reserved channels, such as Emergency Broadcast, Medical Distress and EMT Dispatch, with what you can do on each and the role you'd need for the rest. Tap one to tune it; a channel you can call but not hear tunes as Call only.
- The tune dialog has a Call only switch: the radio transmits and never receives. It is how you call a channel you may not listen to, such as Medical Distress, where anyone can call and only EMTs hear the calls.

## 0.3.0-ptb.44 — 2026-09-24

- The Star Map's Body card shows the air and what is mineable again on bodies whose resources grow in clusters, where it had been showing nothing.

## 0.3.0-ptb.43 — 2026-09-24

- Market's Trade from here can start from any terminal in any system, whether or not you are there or have run /showlocation, and in any ship from the list — plan a run before you fly it.
- Market opens on Prices: every commodity traded in your system with its cheapest place to buy and best place to sell, and a page per commodity listing every terminal that buys or sells it — switch to All systems to look further.
- Market's Trade from here is one list instead of three panels, and every row says the trade itself — "Buy Titanium at MIC-L3 · 7,034 → sell at ARC-L3 · 8,200" — with the profit per trip, the time and the rate; loops that repeat the same trade are folded into one row.
- Terminals in Market open their commodity board in a side drawer, so you keep your place, and show Map and Route to wherever the terminal's location is known.
- Market says how old prices typically are once, at the top, and only marks a price that is much older than the rest, instead of warning on every row.
- Market's trade settings keep the ones you change most — where from, which ship, hold, loading, legal only — in view, with the rest under More options, and the wording says buyer and seller rather than sink and source.

- Market names terminals the short way players do — "TDD Area 18", "MIC-L3" — instead of "TDD - Trade and Development Division - Area 18", and learns the terminals of your system from one quick list rather than reading every quote first.

## 0.3.0-ptb.42 — 2026-09-24

- The Star Map's side card describes the body you are looking at: its air — temperature in °C, pressure, humidity, the top gases — and what is mineable on it, with each ore's scan mass. Click the card's header to fold it to one line; it stays folded until you open it again.

## 0.3.0-ptb.41 — 2026-09-24

- Mining tells you which rock a scan mass belongs to. An ore's page used to list every mass it had ever been found at — Agricium showed four, three of them other ores' rocks that carry a little Agricium — so the header now names the ore's own rock only ("Scans at 3,885"), says so in a sentence you can read rather than a tooltip, and lists the multiples ×2 to ×6 beside it; every deposit row shows its own rock's mass.
- Mining labels the two bands an ore's own rock lists it in — "base" and "bonus", the game's own two entries — so a 9.7–15.7% and a 34.3–84.3% row for the same rock no longer read as two identical deposits.
- The note that only cave deposits have a fixed spot, and that "Map" opens the body, sits at the top of the bodies list now instead of after the last row.
- An ore's page lists each body once, grouped by system — Iron was thirty rows for fifteen bodies, each body saying the same two things — with the ore's own rock's two bands on one line and any other rock it is a trace in named as such ("in Titanium (Ore) rock"). The way it is mined moved from every row to the header.
- The 708-row cave list is gone from an ore's page. Each body says how many surveyed caves it has ("41 caves" beside Daymar) and Map opens the body, where the caves are; the caves themselves belong to the body, not the ore, and every hand-mined ore sits in all of them.
- Compare results say "in Bexalite (Raw) rock · 2%–5%" under Gold instead of leading with the other ore's name, so Gold listed in a Bexalite deposit no longer reads as Gold being Bexalite.
- Mining can start from a place. A Place filter lists every system, planet, moon and belt the map knows, plus "Where I am" for wherever the game last placed you; pick one and the list narrows to what is mineable there — a planet means the planet and its moons. "Find bodies with all of these" respects the same place. Needs the matching Atlas update.
- Mining's Browse / Compare / Identify modes are one list now. A Select button shows the checkboxes; from a selection you can find bodies that have all of them, or Identify them, which stars them.
- The Identify page is a sheet of cards, one per starred ore, each with its rock's scan mass at ×1 to ×6 in large type — made to be read at a glance while the laser is on a rock, not typed into. A reading can still be typed to light the matching card.
- An ore's page lists the asteroid fields and clusters a system places it in without a spot — Lagrange fields, deep-space belts — under the bodies, once the catalog serves them.
- The Star Map's side card shows what is mineable on the body you are looking at, each name a way into the ore's page, with its rock's scan mass beside it.
- The Mining list can be narrowed to how you mine — Ship, Vehicle or Hand — and sorted by name, by how many bodies an ore is found on, or by how many surveyed caves have it.
- Star an ore to track it: from its own page, from the list, or from a blueprint's ingredient row beside the "find where to mine it" crosshair. The list has a Tracked filter, and the star follows you across reloads on this machine.
- "Refines into Iron" on an ore's page is a link now: it opens Blueprints filtered to every blueprint that uses Iron, with a chip to clear the filter. Needs the matching Atlas update; an older one answers the whole list, and the chip still shows what was asked.
- Mining's type sits on the same scale as Star Map and Blueprints now; counts are no longer in the caption colour; the per-row "View on map" buttons are the same Map control the map's own callout uses; compare mode uses real checkboxes; a resource row is a real button on the name rather than a whole table row pretending to be one, so a screen reader keeps the columns.

## 0.3.0-ptb.40 — 2026-09-24

- PTB builds are numbered differently from here on: the version is the next stable's number plus one build counter that never resets, so the build after 0.2.1-ptb.2 is 0.3.0-ptb.40 (39 was cut but never built), and a bigger number after "ptb." is always a newer build.
- Stable builds, when they ship, check for updates from the stable channel's own fixed download link, the same way PTB builds already do; a stable can then be rolled back if a build turns out bad.
- The Star Map's System and Body views are live for everyone now — a full 3D orbital view of a system's planets, moons, Lagrange points and stations, and of one body's own moons and orbital traffic. Camera controls, a precise "you are here" mark, measuring real distance between two bodies, right-click actions, a legend, and touch support all come with it.

## 0.2.1-ptb.2 — 2026-09-24

- Fixed a crash loading the Star Map for any system — the agent's own proxy dropped the field Atlas started sending today for a POI hosted by the star itself (Nyx's own Gateways, Transit Points and stations; 7 of Stanton's own), so the interface received no field at all for it rather than an empty list, and crashed instead of drawing an empty one.

## 0.2.1-ptb.1 — 2026-09-23

- Small text on the Blueprints screens is a step larger, and facts like a blueprint's drop odds, its earn-source and when you earned it are no longer in the dimmest grey, so they're easier to read at a glance.
- Segmented controls across the app — Held and Source on Blueprints, Browse/Compare on Mining, the Star Map's label density — now draw their labels in the same tracked caps as the toolbar buttons, from ordinary sentence-case labels a screen reader can say as words.
- The Blueprints category picker's rows are taller and easier to tap, taller still on a touch screen.
- A blueprint's page now reads as one column at every window size, how to earn it above the recipe, instead of two side-by-side panels that left a large empty box beside the recipe for the many blueprints no mission awards yet.
- The Blueprints header now says, in one line beside the title, how many blueprints there are, how many you hold, and how many a mission is known to award.
- The Blueprints list now loads more rows by itself as you scroll to the bottom, instead of stopping at a "Show more" button every 50 rows; a page that failed to load offers "Try again" in its place.
- Blueprints can now be sorted by name, category or craft time.
- Blueprints' wording no longer mentions Atlas or "the agent" — it says what's going on in plain words, and spells "catalog" the American way like the rest of the app.

## 0.2.0-ptb.1 — 2026-09-23

- Settings' "Reduce motion" toggle now actually does what it's always claimed: the flash when a keybind fires and the blinking offline dot both stop, alongside the Star Map's own camera movement (zoom, pan, locate, reset). Your OS's own reduce-motion setting now does the same automatically too, on top of the in-app toggle.
- The Star Map's "locate me" button now stays clickable and reachable by keyboard even with no position yet — tapping it says why in a toast instead of just going dim with the reason hidden in a tooltip a touch player could never see and a keyboard player could never tab to.
- The Star Map's destination bearing, distance and vertical angle now come from the agent's own continuous guidance — the same numbers the in-game overlay already showed — instead of a second, separately-computed route; it now also says clearly when your position hasn't resolved to a system yet, and keeps showing your last real guidance (marked "not connected") rather than going blank the moment the agent disconnects. "Set route"/"Trace route" buttons across the app are relabelled "Route to" for consistency, and the market's stop links gained one where there wasn't any way to set a destination before.
- A pass on the Star Map's own wording: the cold-start card, the universe tree's summary lines and the destination card no longer read like an error log ("Atlas returned no systems", "catalogued", "the payload publishes…") — they say what's actually going on in plain words. Toolbar buttons ("Universe", "Measure", "Legend", the filter chip) still show in the same tracked all-caps style, but the underlying label is now an ordinary sentence, so a screen reader says the word instead of spelling out letters. "Distribution centre" and "Centre the map on your position" are spelled the American way now, matching the rest of the map; Settings' "Star map" section is capitalized "Star Map" throughout.
- The Star Map's surface grid now actually opens centred on the body, and the toolbar's Reset button returns to that same centred view — both used to pin the grid's top-left corner to the canvas's own top-left corner instead, at whatever the minimum zoom is.
- The Star Map's "where am I / what's selected / where am I going" side card is one card now, at every width — it used to be up to three different things depending on your window size (a click-to-reveal "you are here" callout, a selection callout, and either a one-line "To" bar or a separate 330px tracking column for a tracked destination). "You are here" no longer needs a click on your own marker to show — it's there whenever you have a position fix. The destination section now also shows the vertical angle to the target, not just bearing and distance.
- The Star Map's header is one breadcrumb now ("Stanton › Hurston") instead of a row of system chips plus a plain system/body label — switching systems entirely is the universe drawer's own tree now.
- The Star Map's bottom-left status line is a short status chip now ("123 of 264 places · 141 hidden") — click it for the full sentence, instead of a long always-on line running under the canvas.
- The Star Map's search, filters, layers, measure, legend and universe controls are one toolbar in the canvas's top-left corner now, instead of scattered across three separate clusters. Label density (all markers vs. auto vs. just the selection) is a map control now too, not Settings-only. The legend's own on/off switch moved into the toolbar as a "LEGEND" button; the strip itself still sits at the bottom edge, without the darkened backdrop that used to sit behind it and the readout line below it.
- The Star Map's universe tree is now a drawer you open with the "Universe" chip or the U key, closed by default at every width — it used to be a permanent 268px panel beside the map on a wide window, which is most of the width the map's canvas gives up before you've asked to see anything but the map. Esc closes it, and whether it's open persists across a reload.
- Proposing a new place now lets you say what it's inside — the "Part of" field defaults to the nearest catalogued place your fix already reads as (Area18, say), searchable for a different one, clearable to propose a standalone place instead.
- The Star Map's locate button now works while you're in flight, in orbit or at a station — it used to do nothing unless you were standing on the ground.
- A new position fix now centres and zooms the map on you by itself, instead of only updating the header and leaving you to find the dot.
- "Copy coordinates" on the map's right-click menu now actually copies them.
- The map's destination column no longer shows a made-up elevation, bearing or distance — it now says "–––" for anything it doesn't actually know, and the "Update position" and "Set your position" buttons, which never did anything, are gone.
- The Star Map's loading screen no longer claims Atlas found no systems while your home system is still loading — it now says it's loading.
- Searching the map now dims the places that don't match instead of hiding the rest of the body.
- The map's empty-grid message now tells you whether the filter or the zoom is holding markers back, with a button that fixes the one that's actually the problem.
- The live route readout now says whether it's computing, failed, or waiting on a position, instead of always suggesting you run /showlocation.
- The map's right-click/long-press menu no longer opens off-screen near an edge, and now closes when you click anywhere else, not only on the map.
- A selected place on the map can now be closed with its own button, and Esc now clears a selection when nothing else is open.
- Removed two Settings toggles that didn't do anything: "Keep map interactive when stale" and "Dim chrome while the game is running".
- The map's 3D view can no longer crash the whole app if your graphics driver can't do WebGL.
- A tracked destination can now be cleared from the header, not only from its own place card.
- The map's basemap can no longer be muted to nothing from the layers popover — it can be dimmed, but the ground texture under the markers always stays on.

## 0.1.15-ptb.16 — 2026-09-23

- A blueprint's raw materials now carry a small crosshair mark beside the name to jump to where they're mined, in place of the full-width "Find where to mine this" button that sat under each one.
- A mineable resource's page now shows its scan mass — the reading a ship's mining laser gives a rock before you open the breakdown — so you can recognize it in the field. Shown only for ship-mineable ores, since that reading is a ship-mining tool.

## 0.1.15-ptb.15 — 2026-09-22

- With telemetry turned on, the agent now sends Atlas only its own spans — it had also been uploading its HTTP library's internal trace spans, close to a megabyte a minute even while you were idle, and no longer does.

## 0.1.15-ptb.14 — 2026-09-22

- The "CURRENT LOCATION" readout now names every place between the body and the spot you're standing on — Lorville, then Workers District, for someone at L19 — instead of jumping straight from the body to the innermost one and leaving the city out.

## 0.1.15-ptb.13 — 2026-09-22

- Fixed a place inside a bigger one — Lorville's own Teasa Spaceport or Workers District, for instance — sometimes not being recognized when figuring out where you are from a location name in the game log. Atlas started nesting places like that under their own city, and the piece that resolves your location hadn't caught up.
- The Universe panel's POI list now nests a place like that under its own city instead of listing it as an unrelated entry next to it.

## 0.1.15-ptb.12 — 2026-09-22

- New Mining screen: browse every mineable resource in the game and see which bodies and surveyed caves it's found on, with a map link straight to each cave node. Blueprint recipes that call for a raw material now show a "Find where to mine this" button next to it, when the game files say where that material comes from.
- Mining's "Compare resources" mode: pick 2 to 4 resources and find every body that has all of them at once, instead of checking each one separately.
- The Mining list now says how each resource is mined (Ship, Vehicle or Hand) and on how many bodies and cave nodes it's found, so you can tell what's worth opening without opening it. Every body a resource is found on now shows its system and type, groups its deposits under the body's name, and has a "View on map" button that takes you straight there.

## 0.1.15-ptb.11 — 2026-09-21

- Push-to-talk and the radio next/previous keys can now be bound to a modifier combo — hold Ctrl, Alt or Shift together with another key — instead of only a single key.
- Keybindings can now use most of the keyboard, not just letters, digits and function keys — punctuation, Tab, Enter, the arrow and navigation keys, and the full numpad are all bindable now.
- Added an opt-in diagnostics toggle (off by default, in the setup screen) that sends anonymous performance traces through your account's relay — nothing is sent unless you turn it on.
- The error toast and the red "error" status dot (audio input, blueprints, waypoints) now actually show red instead of rendering with no color at all.
- Every dropdown (Settings, the market panel's ship and origin pickers, the report sheet) now renders with its intended dark styling on Linux instead of a plain native combo box.

## 0.1.15-ptb.9 — 2026-09-18

- The agent now refuses to start a second time on the same machine instead of silently starting halfway (microphone, clipboard watcher and all) and then dying late, near-invisibly, on a port conflict — a real session showed exactly that: `/showlocation` stopped capturing with nothing in the log to say why.
- A clipboard read failure (something else holding it, a permissions change) is now logged instead of silently discarded — it used to be indistinguishable from `/showlocation` simply not being run.

## 0.1.15-ptb.8 — 2026-09-18

- If the agent's UCI session drops while you're flying, HorizonOS now takes you back to the sign-in screen instead of just showing "agent isn't logged into UCI yet" on whatever you were looking at.
- The report sheet now says when it's still checking what the community has already reported, instead of a field looking the same whether nothing's been reported or it just hasn't answered yet.
- Screen readers now hear a short, clear name for the blueprint list's rows, the radio tune dialog's channel-directory rows, the header's current-location control, and push-to-talk — instead of every line of their content run together as one.
- Search and the report sheet's close buttons now say "Close" instead of "esc" — Escape itself still works either way.
- The agent picker now closes on Escape too, once there's already an agent to fall back to.
- Radio: the Tune dialog's preset tiles now show which preset matches the frequency you're on, the same as the compact panel behind it, and its close button says "Done" instead of "esc".
- Waypoints: pressing Escape now backs out of editing a waypoint or a "delete for good?" confirmation, the same as everywhere else Escape backs out of something.
- A blueprint's recipe now says "Checking price…" for an ingredient it hasn't priced yet, instead of leaving the row blank the same way it looks once nobody's found selling it.
- Radio: pressing Escape now cancels a "remove this radio" confirmation, the same as everywhere else Escape backs out of something.
- Market: the "Best move right now" card announces as one short line for a screen reader — the rate and which panel it jumps to — instead of the whole card's text read out as its name.
- Settings › Appearance now calls its colour picker "Livery" and offers eleven manufacturer paint schemes — Aegis, Anvil, Crusader, Drake, Gatac, Greycat, Mirai, MISC, MobiGlass, Origin and RSI — alongside the original Amber, Cyan and Orange, all in one list.
- Waypoints: a row is now the click target for jumping to it on the map, the same as every other list in the app, instead of a separate Map button — Edit and Delete stay as their own smaller buttons. The header's three actions are sized like every other action button in the app instead of standing taller than the rest of the page.
- Waypoints now uses the same status shapes as everywhere else — a dot for synced, a ring for not-yet-synced, a dashed ring for an imported read-only one — instead of its own hand-drawn squares, and the header's actions sit behind a divider from the title.
- Report buttons are now a quiet pencil mark instead of a labelled button, and a blueprint's mission list wears one per mission instead of one per variant — the same reports, with far less shouting on screen.
- On Linux, pinching on a touchpad no longer zooms the whole window — two-finger scroll still zooms the map underneath your cursor, the same as everywhere else.
- Small captions and labels are a touch brighter, clearing the readability floor they always claimed to meet.
- The livery you pick in Settings now reaches every screen, including the pairing-code box and the "Can't reach the agent" notice, which used to stay amber whatever you chose.
- Every status light now has a shape as well as a colour: a dot for live, a ring for stale, a dashed ring for offline and a diamond for an error.
- Settings › Appearance has a new Status colours switch. Colour-safe swaps the green and yellow status lights for blue-green and gold, which stay apart under red-green colour blindness; the shapes are the same either way.
- A place held by an outlaw faction that fires on anyone now also carries a ring around most of its markers, so the map still says who holds it if you can't tell red from green; the key shows the same mark.
- The Radio page no longer calls the transmitting radio "the amber radio" — it says "the highlighted radio", whatever livery you chose.
- Blueprints: every row now shows held-or-not as a shape as well as a colour, and a blueprint row can be opened from the keyboard, not just a click.
- A blueprint's recipe now says where to buy each catalogue-item part and for how much, cheapest first, with a Trace button straight to it; raw materials that aren't sold anywhere are left as they were.
- Blueprints: hovering or keyboard-focusing a row is now clearly highlighted — it used to barely change colour at all.
- Blueprints: the category list is now a dropdown grouped by kind, like the Star Map's filter, showing your progress (like "Size 2  0/116") instead of a long row of wrapping chips.
- Blueprints: a row you already hold now says when you earned it instead of repeating how to earn it, which no longer matters once you have it.
- Market has a jump strip pinned under the header — Refilled, Runs and Loops each show their count and best figure, and a click scrolls straight to that panel instead of a long scroll through all three.
- Market's rows now lead with the one number that matters — the rate or SCU gained — with the route on its own line and the supporting math (capital, decay, timing, age) grouped underneath instead of crowded onto one wrapping line.
- A terminal's commodity board carries the same change: the price leads each row on its own line, with room, fill, the 30-day band and the quote's age grouped underneath.
- Market leads with a "Best move right now" card — the single best figure across Refilled, Runs and Loops, in plain words, so the page states its own answer instead of leaving the comparison to you.
- Market's "From here, in this ship" controls now start collapsed on every screen size, since the summary line already says what they're set to.
- The "Best move right now" card now shows how old its own figure is, the same age every other number on the page wears.
- The jump strip's Refilled pill now shows a rate in aUEC/h, like Runs and Loops, instead of SCU gained, so all three line up for comparison.
- A loop row's disclosure button now says "More", matching every other row, instead of "Legs".
- Market now says plainly when the agent can't be reached, instead of the browser's own "Failed to fetch".
- Market now says once, clearly, when no terminal is picked as your origin yet, instead of repeating the same instruction inside all three panels below.
- Market's jump strip and every row's disclosure button are now plain, honestly-labelled controls — a screen reader no longer hears them announced as tabs they can't actually operate, and jumping to a panel now actually moves keyboard focus there, not just the scroll position.
- Every "More"/"Less" and "Show rows"/"Hide" button on Market now tells a screen reader whether it's open or closed.
- Market's "From here, in this ship" controls now open by themselves the first time something's still missing, instead of leaving the fix behind a small "Change" button the page just told you to find.
- What the whole system can sustain is now a real switch on Market — click P25, Median or P75 and every figure on the page recomputes at that rate, instead of it only being a read-out.
- A loop that wins "Best move right now" now says so honestly — "best as a one-off" when the second lap doesn't hold up, instead of always claiming it repeats.
- When the agent can't be reached, Market no longer shows two warnings that contradict each other about picking an origin.
- The "Best move right now" card now says how its figure compares to what the system can sustain overall.
- Market's Runs and Loops panels have an "Expand all"/"Collapse all" switch for comparing several candidates at once.
- Refilled, Runs and Loops each show five rows by default with a "Show all" to see the rest, instead of the full list always in view.
- Once "Best move right now" has an answer, only the panel it came from stays open on Market — the other two collapse to their summary line, one click away.
- The Star Map has a locate button next to zoom that centres and zooms in on your last position fix, the same as a locate button on any other map.
- Opening the Star Map's filter or layers menu no longer shoves the buttons next to it sideways.
- The Star Map's legend now trails off with "…" instead of cutting a word in half when the map is too narrow to show it in full.
- Screen readers now hear whether a Star Map filter category is fully on, off, or only partly on, instead of just "button".
- Waypoints: deleting one now asks you to confirm first, since there's no way to undo it.
- Waypoints: the reason "Mark my position" is greyed out now stays on screen instead of only showing on hover.
- Waypoints: clearing a name while editing and hitting Save no longer silently keeps the old name — Save waits until you type one.
- Radio: a preset can now be saved from the keyboard — hold Enter or Space on it, the same as holding a click or a right-click.
- Radio: push to talk can now be pressed and held from the keyboard, not just clicked or bound to a key.
- Radio: removing one now asks you to confirm first, since it can't be undone.
- Radio: the tune dialog now closes on the Escape key, not just its own "esc" button.
- Radio: the "Sql" slider is now called "Gate" — Link Protocol is a digital link with no static for a squelch to listen through, and this always just quieted soft audio, not radio noise.

## 0.1.15-ptb.6 — 2026-09-17

- The sign-in screen now says plainly that HorizonOS is an unofficial fan project, not affiliated with Cloud Imperium Games or Roberts Space Industries, instead of leaving that note tucked away in Settings.
- Each channel now has a fixed download link that always gives the newest build: github.com/apexstarcomm/horizonos-releases/releases/download/ptb/HorizonOS.PTB_x64-setup.exe for the PTB, and the same under stable/HorizonOS_x64-setup.exe once the first stable ships.
- Keybindings now live on their own page in Settings, and switching to the next or previous radio can be bound to a key alongside push-to-talk. The numpad + and - keys can be bound too.
- Rebinding push-to-talk away from its default now actually replaces the default: previously the spacebar could keep working for push-to-talk after a different key was bound to it. Space now only works until you bind or clear the key yourself.
- Mouse side buttons (Mouse4 and Mouse5) no longer navigate the app back or forward once bound to an action.
- Switching surfaces now uses Alt plus a key instead of a bare number, and each surface's key can be changed from the same Keybindings page — this one is remembered on this device only.

## 0.1.15-ptb.5 — 2026-09-15

- The map shows who holds a place. An outpost or bunker held by an outlaw faction that fires on anyone (the Nine Tails bunkers) is drawn in red; one whose guards react to your own standing (HeadHunters, Rough & Ready, Citizens for Prosperity) in yellow; everything lawful looks as it did. The key says which is which, and selecting a place says it in words — "Nine Tails · fires on anyone". Needs an Atlas that carries the field; older ones simply draw nothing new.
- Blueprints you earned before installing HorizonOS are picked up too: on each launch the agent reads the game's rotated logs (logbackups) once, and the other of LIVE and HOTFIX when both are installed, and Atlas marks what they say you received. Each file is read one time; nothing is re-sent on later launches.
- A blueprint nothing awards now says so: "no contract or reputation tier in the current build hands it out", instead of guessing at shops. Blueprints only come from finishing contracts.
- Calibration: a proposal that lands you near your anchor but more than 50 m from its catalogued point can now be accepted. The review says how far off it puts you and lets you judge; it still refuses when some other place is nearer than the one you picked.

## 0.1.15-ptb.4 — 2026-09-15

- Blueprint categories are named in plain words: the filter chips, the catalogue rows and a blueprint's page say "Armor" or "Vehicle weapons · size 3" where they showed the game's own codes. The names come from Atlas, so a category the game adds later reads properly without an app update.

## 0.1.15-ptb.3 — 2026-09-15

- Distance now sounds like a digital link failing, not a radio hissing: past a gigameter the voice narrows and loses resolution, further out packets go missing and frames stutter, and under 1.26 Gm it is exactly what was sent. Nothing plays between transmissions any more — the receiver hiss and the squelch tail are gone.
- A Market surface: from where you are, in the ship you are flying, what is worth carrying right now — and what it will actually pay once the buyer fills up. Runs from the nearest terminal ranked by aUEC per hour with the profit after decay beside the quoted figure, loops with what the second lap pays (and a plain "not repeatable" when demand refills too slowly to fly the route twice), and a strip saying what the whole system can sustain. Every quote wears its age, every projection names the refill model it assumed, and the header says when the quotes last changed.
- The Market's ship defaults to the one your game log names — the log says which ship you are in when you plot a quantum route — with its hold and drive from Atlas where known. Any other ship can be picked from Atlas's own list; where Atlas has no cargo grid for a hull yet, the hold comes from a small table in the app or is typed in, and the row says which. Legal-only, loading class, refill bracket, cross-system, wallet and quote age are controls, each with a sentence on what it changes.
- A "worth flying now" panel lists the sinks that regained room since you last looked at them, with the best source for each. Your looks are kept on this device only; a terminal counts as looked at when you open its board, when you are standing at it, or when you say so.
- Every terminal named on the Market opens its commodity board: what it buys and sells, how much room each sink has left, how full it is against the price curve, the 30-day band and how old each report is. The same board sits on a terminal's page.
- Commodity quotes come from UEX; the surface carries the Powered by UEX badge, linking to uexcorp.space.

## 0.1.15-ptb.2 — 2026-09-13

- The push-to-talk key the agent watches on the game PC can now be set from Settings › Connection on any paired device: click the key and press the one you want, or pick it from a list, and choose hold or toggle. It is saved on the agent and takes effect right away, so every device paired to it sees the same key.
- Mouse side buttons (Mouse4 and Mouse5) can now be the agent's push-to-talk key.
- The -PttKey, --ptt-key and HORIZONOS_PTT_KEY options now only set the key the first time the agent runs; after that the key saved on the agent is the one that counts.
- Changing the push-to-talk key or its mode while transmitting ends that transmission.
- You can now report on where you are. A REPORT button in the header opens a sheet for the nearest catalogued place: say whether it is still there, closed or gone, and confirm or correct its landing pad count, hangars, armistice zone and services; every report is dated by your /showlocation fix. The same sheet shows what other players have reported so far, and flags a value the game's files have since moved away from.
- You can propose a place the catalogue does not carry, from your current fix: a name, a category and an optional description. A reviewer accepts proposals by hand, and the sheet tells you when a catalogued place already sits within a kilometre.
- Buying at a kiosk now reports the price the kiosk quoted, on its own: the agent forwards the game's own shop line to Atlas, which turns it into a community price on that terminal. Your own name is blanked before the line leaves the game PC, and the agent reads nothing else out of it.
- The report sheet now offers everything your fix names — the system, the body and the nearest place — and the same sheet opens from a blueprint's page, from each contract that awards it (the ones the game gives no title can be given one) and from a ship's page, for whatever Atlas takes reports on there: a description, a body's designation, a ship's role, a note on a recipe.
- Both report controls follow the Contribute setting under Settings › Data & honesty; turn it off and they disappear.

## 0.1.15-ptb.1 — 2026-09-13

- A blueprint the game gives no display name shows its internal key, marked as such, instead of a placeholder string.
- Distance is audible now. A station a few gigameters away arrives with a faint static under the voice; ten out, the band narrows and the static rises; past twenty, the voice breaks up in dropouts and flutter; near the 40 Gm horizon it is fragments under the noise. Under 1.26 Gm it is exactly what they sent. This follows the Link Protocol's own coherence model, the same one that drives the signal meter.
- Each radio's meter now shows how far away the station it is hearing is, worked back from the coherence score — "degraded 42% · ≈ 10 Gm".
- Range is only scored between two stations that have both run /showlocation. When that isn't the case the meter reads "no fix" instead of a misleading "degraded 75%", the voice plays clean, and the Radio screen says to run /showlocation.
- Powered radios carry a faint receiver hiss between transmissions, and a short squelch tail when a station unkeys, so a live channel no longer sounds like a dead speaker. Both follow the radio's own volume and ear, not its squelch.
- Settings › Audio has a "Link range effects" switch for all of the above. Off, every transmission plays clean and the radios are silent between them; the meter still shows the zone.

## 0.1.14-ptb.38 — 2026-09-12

- Keeps the Blueprints screen working with Atlas's new item catalogue, which now comes from the game files and grades items with a number instead of a letter.

## 0.1.13-ptb.37 — 2026-09-12

- New Blueprints screen: search the game's 1,608 blueprints, open any of them to see which contracts or reputation tiers award it (with the odds), what it costs to craft, and whether you already hold it. Filter by held / not yet and by whether a mission is known to award it.
- The agent now passes the game's on-screen notifications to Atlas, which records the blueprints you receive in game — that is what the Blueprints screen's "earned" marks come from. Blueprints you already received are picked up from your existing game log the first time the new agent runs. You can also mark one by hand.

## 0.1.12-ptb.36 — 2026-09-12

- Voice settings say "Link Protocol", the name you know it by, instead of an internal one.

## 0.1.11-ptb.35 — 2026-09-11

- No changes for players. Release bookkeeping only.

## 0.1.10-ptb.34 — 2026-09-11

- No changes for players. A fix to how release notes are published, and the first build to prove it end to end.

## 0.1.9-ptb.33 — 2026-09-11

- The update screen now tells you what a new build changes, and every build's notes are collected at github.com/apexstarcomm/horizonos-releases/blob/main/CHANGELOG.md.

## 0.1.8-ptb.32 — 2026-09-11

- Tap your current location in the header to drop a waypoint right where you are. That's the third way to mark your position, next to the "You" marker on the map and the Waypoints page.

## 0.1.7-ptb.31 — 2026-09-11

- Mark where you are: after running /showlocation in game, tap the "You" marker on the map or "Mark my position" on the Waypoints page to drop a waypoint at your exact spot. It's named after the nearest place and notes how old the fix was and how high up you were.
- The header names your system as soon as a position resolves, instead of saying "No position" while the map already shows you.

## 0.1.6-ptb.30 — 2026-09-11

- The Star Map opens straight on the surface view — the one you use in flight — on the planet with the most mapped places in your system, instead of an empty rock in Nyx.
- The map now fills the whole panel (it was drawing in the top third), and the Pyro and Stanton buttons work before you've opened that system.
- Place names no longer pile on top of each other or cover their neighbours' markers, and they sit on whichever side has room.
- On a tablet: press and hold anywhere on the map does what right-click does, tapping near a marker picks the nearest one, holding a radio preset stores the current frequency, and push-to-talk works under a thumb.
- Radio panel controls are bigger and say what they do — ON/OFF, REMOVE, LEFT/BOTH/RIGHT — and the first radio you add is ready to transmit without a second click.
- The status lights say what they mean: AGENT is the link to the game PC, and IN GAME, MENU or NO GAME is the game itself. The old GAME LIVE showed green with the game closed.
- The map's filter button says what it's hiding, like HIDING NATURAL · OTHER, instead of "5 OFF".
- Settings are written in plain language, and a couple of developer toggles are gone.
- Empty screens tell you the one thing to do next.
- Removed for now: the search box and SET button in the header, and the System and Body map views. Settings is in the bottom bar on tablets.

## 0.1.5-ptb.29 — 2026-09-10

- Updating shows a download screen with progress instead of installing in silence.

## 0.1.4-ptb.28 — 2026-09-09

- In-game overlay: a small panel over the game showing the bearing and distance to your destination, from your last /showlocation. Turn it on under Settings › In-game overlay; the game needs to run in borderless windowed mode.
- Your destination now lives on the agent, so it survives closing the interface and shows on every device you've paired.

## 0.1.3-ptb.27 — 2026-09-07

- The mic meter says "silent" and names the likely cause instead of showing -inf.

## 0.1.3-ptb.26 — 2026-09-07

- Radio voice is high quality only now — full-band, with your voice isolated from the room before it leaves your machine — and there's an Audio page in Settings for the input and output device, gain, volume, voice isolation and a mic test.
- Voice goes through Link Protocol at link.apexstarcomm.space by default on new installs.
- On Linux, /showlocation is read from the Wayland clipboard too.

## 0.1.2-ptb.25 — 2026-09-03

- Opening the interface at a direct address like /waypoints from another device no longer fails.

## 0.1.2-ptb.24 — 2026-09-03

- A rebuild of ptb.23 with no visible changes.

## 0.1.2-ptb.23 — 2026-09-03

- The high-resolution map textures are fetched from the web as you need them instead of shipping in the installer, which is about 300 MB smaller.

## 0.1.2-ptb.22 — 2026-09-03

- The first public test build with an installer. A setup screen on first launch, the agent in the tray with the pairing code a click away, automatic updates on both channels, and the agent reachable from a tablet or laptop on your LAN (switched on in setup).
