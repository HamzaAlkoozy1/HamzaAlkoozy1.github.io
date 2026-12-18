# 72 alerts in one day. One query with no finish line.

2026-12-18 · Hamza Alkoozy

🚨 72 alerts in one day, and every site we run hit the database time limit.
The culprit was one innocent-looking query, and the real fix was to make MongoDB stop early, not to make it search less 👇

## 😱 What broke

On 14 December, a background job that builds a site-wide "most recent results" list started failing everywhere.

The query had no date bound. MongoDB's query planner had several indexes to choose from, so it raced them against each other. None of them got there in time, and the query hit `maxTimeMS` at 5,000 ms 😬

The list only needed the newest 30 rows, yet the database was searching as if it needed all of them.

## 🔧 The fix (in three moves)

**Move 1: point the way.** I hinted the newest-finished index so the planner stopped racing. Same rows came back ✅

**Move 2: a quick patch.** I limited the site-wide read to the last 12 hours, so the search stopped hitting the time limit.

**Move 3: the real fix.** The twist 🕵️ was the sort. It used more than the finish time, so the index could not give the order on its own, and MongoDB had to collect rows before it could sort them. I changed it to sort on finish time only:

```php
$items = $collection->find([], [
    'sort'  => ['done_at' => -1],
    'hint'  => ['done_at' => -1],
    'limit' => 30,
]);
```

Now the index gives the order, and the search stops at 30 🎯 The second read that tops up the list skips the ids already listed. With that in place, I dropped the 12-hour patch.

## 💡 The lesson

A `limit` only saves you if the index can give the order. If the sort does not match the index, the database still reads everything before it can return the first row 🤔

Patches buy time. Fixing the shape of the query fixes the problem.

Small sort, big difference. Happy querying! 🚀

Source: https://hamzaalkoozy1.github.io/posts/72-alerts-in-one-day-one-query-with.html
© 2026 Hamza Alkoozy · All rights reserved
