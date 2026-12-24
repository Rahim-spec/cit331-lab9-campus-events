# Lab 9 notes

## Task 1: arrays
1. What does `unset()` leave behind in the keys of an indexed array?
   It leaves a gap in the keys (for example, deleting index `1` leaves keys `0` and `2` instead of renumbering them).
2. Why did `array_filter` print keys 2, 3, 4? How do I get a fresh list?
   `array_filter()` preserves the original array keys of the matching elements. Wrapping the result in `array_values()` re-indexes it into a fresh list starting from `0`.
3. What is the PHP equivalent of JavaScript's map, filter and reduce?
   `array_map()`, `array_filter()`, and `array_reduce()`.
4. What does `usort` need as its second argument, and what does `<=>` return?
   It needs a comparison callback function. The spaceship operator (`<=>`) returns `-1` if the left value is smaller, `0` if equal, and `1` if the left value is larger.
5. Why is an array of records the same shape as JSON?
   An array of associative arrays maps directly to a JSON array of objects, which is exactly how `json_decode($json, true)` returns data.

## Task 2: storage
1. What does `LOCK_EX` do and why does a web application need it?
   It acquires an exclusive lock on the file while writing, preventing two concurrent requests from writing to the file at the same time and corrupting it.
2. What does `loadEvents` return when the file is damaged? Why not let the error show?
   It catches the `JsonException` and returns an empty array `[]`. Showing raw errors can break the page layout and leak internal server paths or file details to visitors.
3. Why is the `data` folder blocked with `.htaccess`?
   Because `Require all denied` prevents anyone on the web from directly downloading `data/events.json` in a browser, while PHP can still read/write it from the disk.
4. What did the test page print for each row?
   Events before: `6`, Next id: `7`, Saved with a temporary event: `yes`, Events while the temporary one exists: `7`, `findEvent(7)` found it: `yes`, Restored the original list: `yes`, Events after restoring: `6`.
5. What would happen to the data if two visitors saved at the same instant without a lock?
   Their writes could interleave or overwrite each other (a race condition), resulting in lost updates or a corrupted/invalid JSON file.

## Task 3: list
| Address | Events shown |
| --- | --- |
| `category=Workshop` | 2 |
| `when=upcoming` | 4 |
| `when=past` | 2 |
| `q=lab` | 3 |
| `category=Talk&when=past` | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function?
   In PHP, anonymous functions (closures) do not automatically inherit variables from the outer scope. `use (...)` imports those variables into the closure so the filter logic can read them.
2. Why is the date compared as a string (`"2027-01-12" < "2027-02-01"`) and why does this work?
   Because the dates are stored in ISO 8601 format (`YYYY-MM-DD`). With most significant units first and leading zeros, alphabetical (lexicographical) order matches chronological order.
3. Why are the flash messages looked up in an array instead of printed?
   Using a whitelist array ensures only predefined messages can be displayed, preventing Cross-Site Scripting (XSS) if someone injects HTML or JavaScript into `?msg=`.
4. Which array functions calculate the statistics?
   `count()`, `array_filter()`, `array_sum()`, `array_column()`, and `array_count_values()`.

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve?
   After handling a valid `POST` submission, the server redirects the browser to a `GET` page. This stops the browser from asking "Resubmit the form?" and creating duplicate events when the user refreshes (F5).
2. Which function validated the seats? What does it return for `"ten"`?
   `filter_var()` with `FILTER_VALIDATE_INT` (and `min_range` / `max_range` options). It returns `false` for `"ten"`.
3. How is the date validated (two checks)?
   First, `DateTimeImmutable::createFromFormat("!Y-m-d", $old["date"])` combined with verifying `$date->format("Y-m-d") === $old["date"]` confirms it is a real calendar date in the exact `YYYY-MM-DD` format. Second, `$date < new DateTimeImmutable("today")` ensures the date is not in the past.
4. What was the message when I changed the category value in DevTools?
   `"Choose a category from the list."`
5. Where should text be escaped: when it is saved or when it is printed? Why?
   When it is printed (using `e()`). Storing raw data keeps the JSON file honest and reusable for other formats (like CSV or JSON APIs), while escaping on output prevents XSS in HTML.

## Task 5: delete and export
| Address | Status | What the page shows |
| --- | --- | --- |
| `events.php` | 200 | The Campus Events list, stats tiles, and filter toolbar |
| `delete.php` (typed in the address bar) | 405 | `405 Method Not Allowed: use the Delete button on the events page.` |
| `nonexistent.php` | 404 | Apache Not Found error page |
| `data/events.json` | 403 | Forbidden error page (blocked by `.htaccess`) |
| `export.php` | 200 | Triggers a file download (`events-YYYY-MM-DD.csv`) |

1. Why must delete use POST?
   A `GET` link can be triggered accidentally by browser prefetching, search crawlers, or an embedded `<img>` tag on another site. State-changing actions must use `POST`.
2. What do the two headers in `export.php` do?
   `Content-Type: text/csv; charset=utf-8` tells the browser the response is UTF-8 CSV data, and `Content-Disposition: attachment; filename="..."` tells the browser to download it as a file instead of displaying it.
3. Why does `delete.php` use `basename()` before `unlink()`?
   To strip any directory path characters (like `../`) so a manipulated filename cannot trick the server into deleting files outside the `uploads/` folder.
4. What does `fputcsv` do for a value that contains a comma?
   It automatically wraps the value in double quotes (and escapes any internal double quotes by doubling them) so Excel keeps it in a single cell.

## Task 6: upload
| Test | Result |
| --- | --- |
| Normal PNG | Accepted, saved under a random hex name, and shown as a thumbnail in the list |
| File over 1 MB | Refused with `"The poster must be smaller than 1 MB."`; no event saved |
| `fake.jpg` (really text) | Refused with `"The poster must be a real JPG, PNG or WEBP image."` |
| `shell.png` (really PHP) | Refused with `"The poster must be a real JPG, PNG or WEBP image."` |

1. Why is the real type checked with `finfo` and not with the file name or the browser's type?
   Both the file extension and the MIME type sent by the browser can be easily faked by a user. `finfo` inspects the actual binary contents (magic bytes) of the file on the server.
2. Why does the file get a random name?
   To prevent overwriting existing files, eliminate dangerous characters or path traversal (`../../`), and stop attackers from guessing uploaded filenames.
3. What does `.htaccess` in `uploads` protect against?
   It prevents Apache from executing any `.php`, `.phtml`, `.phar`, or `.php[0-9]` files that might somehow end up in the folder, and `Options -Indexes` disables directory listing.
4. Which PHP settings limit upload size? (Search `upload_max_filesize` in `php.ini`.)
   `upload_max_filesize` and `post_max_size`.

## Task 7: attack table

| # | What I did | What happened | Code that stopped it |
| --- | --- | --- | --- |
| 1 | Added an event with title `<img src=x onerror=alert(1)>` | Shown literally as text; no alert popup ran | `e()` (`htmlspecialchars`) when printing in `events.php` |
| 2 | Opened `events.php?q=<script>alert(1)</script>` | Shown as plain text inside the search input | `e($q)` in `events.php` |
| 3 | Opened `delete.php` directly in the address bar | Returned HTTP 405; no data was deleted | `$_SERVER["REQUEST_METHOD"] !== "POST"` check in `delete.php` |
| 4 | Changed the hidden `id` input to `abc` in DevTools and submitted Delete | Redirected with `"That event does not exist."`; no data changed | `filter_var($_POST["id"] ?? "", FILTER_VALIDATE_INT)` in `delete.php` |
| 5 | Uploaded an image larger than 1 MB | Rejected with size error message; nothing saved | `$file["size"] > 1_000_000` check in `add.php` |
| 6 | Uploaded a text file renamed to `.png` | Rejected with real image error message; nothing saved | `finfo(FILEINFO_MIME_TYPE)` and `getimagesize()` in `add.php` |
| 7 | Opened `data/events.json` and `uploads/` in the browser | Returned 403 Forbidden and blocked directory listing | `Require all denied` in `data/.htaccess` and `Options -Indexes` in `uploads/.htaccess` |
| 8 | Opened `api/events.php?id=1%20OR%201=1` | Returned HTTP 404 JSON error (`{"error":"Event not found"}`) | `filter_var($_GET["id"], FILTER_VALIDATE_INT)` in `api/events.php` |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): Add CSRF tokens to the add and delete forms, require user authentication (sessions + hashed passwords) before allowing edits or deletions, and move storage from a flat JSON file to a MySQL database.
```[cite: 1]