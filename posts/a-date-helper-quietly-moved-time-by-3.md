# A date helper quietly moved time by 3 hours

2026-11-27 · Hamza Alkoozy

⏰ One small date helper silently moved a moment in time by 3 hours.
No error, no crash, no warning. Just a "last N hours" check that was quietly looking at the wrong window 👇

## 😱 What broke

The API had a date helper built for calendar boundaries: "start of day", "start of month". For that job it was perfect.

Then it ended up somewhere else. A "last N hours" check ran it on a time stored in UTC.

Here's the twist 🕵️ The helper didn't *convert* the time to another timezone. It kept the wall-clock numbers and only changed the timezone label.

So `09:00 UTC` became `09:00` in another zone. Same digits, different moment in time. The instant shifted by +3 hours, and every "last N hours" check ran against a window that was 3 hours off 😬

The code looked so innocent:

```php
// $createdAt is stored in UTC
$local = toCalendarZone($createdAt); // same digits, new label
$isRecent = $local > $since;         // compares the wrong instant
```

## 🔧 The fix

I found it and fixed it in two commits. For instants, I stopped relabelling and compared absolute timestamps instead:

```php
$since    = time() - $hours * 3600;
$isRecent = $createdAt->getTimestamp() >= $since;
```

- ✅ a timestamp is the same number in every timezone
- 📅 the helper stays, but only for calendar boundaries
- 🧭 "last N hours" now means exactly N hours

## 💡 The lesson

Dates and instants are not the same thing 🤔

- **A calendar boundary** ("start of today") depends on the timezone, so the label matters.
- **An instant** ("3 hours ago") is a point on a line. Compare it as an absolute timestamp, and the timezone can't move it.

My rule now: calendar helpers only for calendar boundaries. For "how long ago", compare timestamps. Every time.

Time is tricky, but it can be tamed. Happy coding! 🚀

Source: https://hamzaalkoozy1.github.io/posts/a-date-helper-quietly-moved-time-by-3.html
© 2026 Hamza Alkoozy · All rights reserved
