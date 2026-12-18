# Never paid? Stop asking the database twice

2026-12-11 · Hamza Alkoozy

🔍 Our "never deposited" rule asked MongoDB one huge "not in" question, then read every page of users a second time.
One flip of the question fixed both, and a test now counts the queries to prove it 👇

## 😱 What broke

Our app builds user lists from rules like "zero deposits", "fewer than N" or "at most N".

These "count is low" rules are sneaky. The answer is almost everyone: every real user except the few who reach the count.

The old path took the long way around 🐢

- one giant "not in the depositors" query
- then a second read of every single page of users

So the same users got read twice, every time the rule ran 😬

## 🕵️ The clue

The twist hid in the shape of the answer. The depositors are the *small* set. The users are the big one.

So why ship a huge exclusion list to the database? Hold the small set in memory and walk the big one once.

## 🔧 The fix

Flip the comparison ("eq 0" becomes "at least 1"), fetch that small set once, then stream the users and skip them:

```php
// "count is low" = every real user minus the few who reach it
$present = array_fill_keys($idsThatReachTheCount, true);

return $userIdCursor
    ->reject(fn (string $id) => isset($present[$id]));
```

- ⚡ one lazy server cursor over the users, with an O(1) `isset()` skip per id
- ⏳ `noCursorTimeout`, because one page can outlast MongoDB's 10-minute idle limit
- 🧹 demo users stay out, since the cursor walks the base user query

## ✅ The proof

I wrote a test with 250 real users and a page size of 30, so every rule spans several pages.

It checks four rule shapes against the set-based evaluation and asserts no id comes out twice. Then an ext-mongodb `CommandSubscriber` counts the commands: exactly 1 query for users and 1 for the depositor list, whatever the page count 🎯

## 💡 The lesson

When the answer is "almost everyone", don't describe everyone. Describe the few, and subtract 🤔

And if a change is about query count, make the test count the queries.

Fewer reads, same answer. Happy coding! 🚀

Source: https://hamzaalkoozy1.github.io/posts/never-paid-stop-asking-the-database-twice.html
© 2026 Hamza Alkoozy · All rights reserved
