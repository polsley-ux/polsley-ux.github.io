# Wx ↔ Claude sync

Wx (rolodex/index.html) syncs with a PRIVATE repo (default `polsley-ux/wx-data`) using a GitHub key that Ryan pasted into Wx (Settings → Data → Sync with Claude). The key is stored only on his phone.

- `data.json`: full snapshot Wx pushes after changes (photos replaced by a placeholder, no passcode). Read this to answer questions about contacts and plans.
- `inbox.json`: a JSON array of operations for Claude to write. Wx applies them on open/unlock, when it comes to the foreground, and every 60 s, then resets the inbox to `[]`.

Operations:
- `{"op":"add","contact":{name,city,country,tier(1-3),description,instagram,whatsapp,notes,metVia,status(New|Talking|Dating|Paused|Done),firstMeet,where,outcome(great|okay|bad),date(YYYY-MM-DD)}}`
- `{"op":"update","match":{name,city}|{id},"set":{...same fields}}`
- `{"op":"log","match":{...},"type":"date|text|call|other|firstMeet","text":"...","date":"YYYY-MM-DD"}`
- `{"op":"plan","date":"YYYY-MM-DD","slot":"afternoon|evening","match":{name}|null,"event":"Dinner","time":"HH:MM"}` (time optional; 24h), or `"clear":true`
- `{"op":"delete","match":{...}}` (only when Ryan explicitly asks)
- `{"op":"spot","spot":{"name","cat","city","country","area","notes","maps"}}` adds or updates a Best place (matched by name + city). Categories: Cocktails, Clubs, Restaurants, Tacos, Chinese, Sushi, Seafood, Italian, Coffee, Brunch, Shopping, Bowling, Gyms, Massage, Beach, Parks (new ones are created automatically).
- `{"op":"askout","match":{name,city},"kind":"askout|meetup","note":"..."}` puts someone on the home "Ask out & meet up" list (`"remove":true` takes them off; `"top":true` marks them ⭐ Next and puts them first). Ryan taps ✓ Done in the app, which logs it.
- `{"op":"birthday","match":{name,city},"birthday":"YYYY-MM-DD"}` (or "MM-DD" if no year). Home shows a "Birthdays this week" card plus a reminder banner on open when anyone's birthday is within 7 days. Ryan can also type it on the Edit screen; the Birthdays page lists who is next and who still needs one. `add` and `update` (`set`) accept `birthday` too. When he adds someone, include the birthday if he gives it.
- `{"op":"photo","match":{name,city},"data":"data:image/jpeg;base64,..."}` sets a contact photo. Make it a 256×256 center-cropped JPEG (quality ~0.85) first. `add` also accepts `"photo"` in the same format.
- `{"op":"where","from":"YYYY-MM-DD","to":"YYYY-MM-DD","city","country","note"}` sets where Ryan will be (or `"clear":true`). Fill from his Apple Calendar (hotel stays, CrewSchedule) when he asks. data.json has `where` (by date) and `here` (last phone location: lat/lng, nearest known city, time; updated only when Wx is opened).
- Spots also take `"rating"` (1–5, halves OK) and `"review"` (his words). Lists sort best-rated first.
- `{"op":"motivation","title","url"}` adds a motivation video link to the Approaches card (`"remove":true` to remove).
- `{"op":"spotdelete","spot":{"name"}}`
- Plans take `"place":"Place name"`; it links to a Best place with that name, or is saved as free text.

Always append to the existing inbox array; never overwrite pending ops.

## Meetups → Apple Calendar
When Ryan tells Claude about a meetup (in the Claude iPhone app), also create an event in his red "Meetups" Apple calendar, with alerts 1 day before and 2 hours before. Event title: "Meetup: <person> · <event>", location = the place name and area. Default times when he gives none: afternoon = 12:00 PM, evening = 6:00 PM (his local time). If he gives a time (e.g. 9 AM), put it in the slot's "time" and use it for the calendar event. Meetups he types into Wx himself don't reach the calendar.

## Standing requests
- Whenever Ryan talks about Wx, check data.json for contacts without a photo and ask him for one (he wants every contact to have a photo).
- After a meetup date has passed, ask Ryan how the place was (rating 1–5 and a short review) and save it on that Best place.
- Ryan's goal: one approach every day. When he tells Claude about an approach, log it as `add` with firstMeet, where, outcome (great|okay|bad), `firstMeet` text = what happened, and `win` = one positive thing about it (ask for it if he does not say). For an existing contact use `log` with type firstMeet plus outcome and win.

## Prayer app (polsley-ux.github.io/prayer)
Same private repo and key. Files: `prayer-data.json` (backup Claude reads) and `prayer-inbox.json` (ops). Goal 2 hours/day. Every op has `"date":"YYYY-MM-DD"`; optional `"city"` and `"place"` (Home, Hotel room, Church, Car, Outside, Crew room, Gym…).
- `{"op":"log","date","minutes":60,"label":"Morning · 1 hr","city","place"}`
- `{"op":"journal","date","tags":[...],"scripture":"Psalm 46:10","message":"what God said / supernatural","note","prayedFor":["request text"]}`. Tags include: Prayed in tongues, Felt God's presence, Peace, Joy, Tears, Gratitude, Worship, Repentance, Silence / listening, Distracted, Felt dry, Sleepy, Heard God's voice, A message, Supernatural occurrence, A word / impression, Scripture came to mind, A picture / vision, Direction, Conviction, Comfort.
- `{"op":"request","date","text"}` adds a prayer request; `{"op":"answer","date","text","answer"}` marks it answered.
- `{"op":"video","date","url","title"}` adds a reel or YouTube video to the top Watch button.
After Ryan prays, ask what happened and log time, place, verses, tongues, messages, requests.
