# 01 — PHP Fundamentals

This chapter is the core of the whole course: the language itself. Read it slowly and
run the snippets. Everything in the security chapters is just these basics plus
"...and here's where that goes wrong."

Run any snippet by saving it to a file and doing `php file.php`, or paste several into
one file as you go.

---

## 1. The PHP tag and your first script

PHP code lives between `<?php` and `?>`. Anything **outside** those tags is sent to the
output as-is (that's how PHP mixes with HTML).

```php
<?php
echo "Hello, hacker.\n";
```

Notes that matter:

- `echo` prints to output. `\n` is a newline (only inside **double** quotes — more on
  that below).
- Statements end with a semicolon `;`. Forgetting it is the #1 beginner error.
- If a file is **pure PHP**, the convention is to *omit* the closing `?>`. This avoids
  accidental whitespace being sent to the browser — which matters a lot later (it can
  break `header()` calls and cookies).

A file that mixes HTML and PHP:

```php
<h1>User profile</h1>
<p>Welcome, <?php echo "guest"; ?>!</p>
<?php
// You can open and close PHP as many times as you like.
?>
<footer>Done.</footer>
```

**Security seed:** the fact that `<?php ... ?>` executes *wherever it appears* is the
root of two huge bug classes — **file inclusion** (make the server `include` a file you
control) and **malicious uploads** (upload `shell.php`, get it executed). Keep it in
mind.

### Comments

```php
<?php
// single line
# also single line (shell-style)
/* multi
   line */
echo "done\n";
```

---

## 2. Variables

Variables start with `$`. No type declaration — PHP figures out the type from the value.

```php
<?php
$name = "Ada";
$age = 36;
$isAdmin = false;
$pi = 3.14159;

echo $name . " is " . $age . "\n";   // string concatenation with .
```

Rules:
- Case-sensitive: `$name` and `$Name` are different.
- Must start with a letter or `_`, then letters/digits/underscores.
- Uninitialized variables are `null` and will emit a warning when used (good — it helps
  you catch typos).

**Variable variables** (you'll see these in CTFs and sneaky code):

```php
<?php
$key = "color";
$$key = "red";     // creates a variable named $color
echo $color;       // red
```

And `extract()` — turns an array into variables. It's a classic foot-gun because it can
**overwrite existing variables** from user input:

```php
<?php
$isAdmin = false;
extract($_GET);          // if URL has ?isAdmin=1 ... $isAdmin is now "1"
```

We'll revisit this; just register "extract() on user input = danger."

---

## 3. Data types

PHP has these primitive types: **string, int, float, bool, null, array, object**
(plus `callable`, `resource`, `iterable`).

```php
<?php
var_dump("hi");     // string(2) "hi"
var_dump(42);       // int(42)
var_dump(3.14);     // float(3.14)
var_dump(true);     // bool(true)
var_dump(null);     // NULL
var_dump([1,2,3]);  // array(3){...}
```

`var_dump()` is your best friend for debugging and for understanding type-juggling
bugs — it shows both **type and value**. Use it constantly.

Check and convert types:

```php
<?php
$x = "123";
var_dump(is_string($x));   // true
$n = (int)$x;              // cast to int -> 123
$n = intval($x);           // same idea
var_dump(gettype($n));     // "integer"
```

Useful type checks: `is_int`, `is_string`, `is_array`, `is_null`, `is_numeric`,
`is_callable`.

> `is_numeric("0x1A")` is `false` in modern PHP but `is_numeric` accepts strings like
> `"1e3"`, `" 12"`, `"-0.5"`. When you review code, note *which* check a developer used —
> the wrong one is often the bug.

---

## 4. Strings (very important for this field)

String handling is where a lot of hacking happens: building payloads, decoding data,
parsing responses, bypassing filters.

### Quotes behave differently

```php
<?php
$name = "world";
echo "Hello $name\n";     // Hello world   (double quotes INTERPOLATE variables)
echo 'Hello $name\n';     // Hello $name\n (single quotes are LITERAL, \n not special)
echo "Tab\tEnd\n";        // \t and \n work in double quotes
```

Rule of thumb: **single quotes = literal**, **double quotes = interpret `$vars` and
escapes**. This matters for security — in SQL strings, double quotes that interpolate a
user variable straight into a query is exactly how SQL injection happens.

### Concatenation and interpolation

```php
<?php
$a = "foo";
$b = "bar";
echo $a . $b . "\n";              // foobar
echo "{$a}_{$b}\n";               // foo_bar  (braces clarify where the var ends)
$arr = ['user' => 'ada'];
echo "Hi {$arr['user']}\n";       // Hi ada   (braces needed for array access in strings)
```

### Essential string functions

```php
<?php
$s = "  Hello, World  ";
echo strlen($s), "\n";                 // length (bytes)
echo trim($s), "\n";                   // remove surrounding whitespace
echo strtolower($s), "\n";             // lowercase
echo strtoupper($s), "\n";             // uppercase
echo str_replace("World", "PHP", $s);  // find/replace
echo "\n";

$path = "admin/users/view.php";
echo substr($path, 0, 5), "\n";        // "admin"  (start, length)
var_dump(strpos($path, "users"));      // 6  (position, or false if not found)
var_dump(str_contains($path, ".php")); // true (PHP 8+)
var_dump(str_starts_with($path, "admin")); // true (PHP 8+)
```

**`strpos` returns `false` OR `0`** — a classic bug trap:

```php
<?php
// WRONG: if the needle is at position 0, this is "falsy" and the check fails
if (strpos("admin/panel", "admin")) { echo "has admin\n"; }   // prints nothing!
// RIGHT: use strict comparison
if (strpos("admin/panel", "admin") !== false) { echo "has admin\n"; }
```

Splitting and joining:

```php
<?php
$csv = "a,b,c";
$parts = explode(",", $csv);      // ['a','b','c']
$joined = implode("-", $parts);   // "a-b-c"
```

Formatting:

```php
<?php
printf("User %s has %d points (%.1f%%)\n", "ada", 42, 87.5);
$msg = sprintf("ID=%04d", 7);     // "ID=0007"  (returns string instead of printing)
echo $msg, "\n";
```

### Encoding/decoding (bread and butter for a hacker)

```php
<?php
echo base64_encode("secret"), "\n";          // c2VjcmV0
echo base64_decode("c2VjcmV0"), "\n";         // secret

echo urlencode("a b&c=d"), "\n";              // a+b%26c%3Dd
echo urldecode("a+b%26c%3Dd"), "\n";          // a b&c=d

echo bin2hex("AB"), "\n";                     // 4142
echo hex2bin("4142"), "\n";                   // AB

echo json_encode(['u' => 'ada', 'admin' => true]), "\n";
$obj = json_decode('{"u":"ada"}', true);      // true = decode to array
echo $obj['u'], "\n";                         // ada
```

### Hashing (you'll meet these in auth code)

```php
<?php
echo md5("password"), "\n";                   // fast, BROKEN for passwords
echo sha1("password"), "\n";                  // also unsuitable for passwords
echo hash('sha256', "password"), "\n";

// The RIGHT way to store passwords in PHP:
$hash = password_hash("hunter2", PASSWORD_DEFAULT);
var_dump(password_verify("hunter2", $hash));  // true
```

> When reviewing auth code, `md5(`/`sha1(` on a password is an immediate red flag.
> Correct code uses `password_hash` / `password_verify`.

---

## 5. Operators and TYPE JUGGLING (PHP's famous footgun)

Arithmetic (`+ - * / % **`), assignment (`= += -=` ...), string (`.` and `.=`) are
normal. The interesting part for security is **comparison**.

### Loose `==` vs strict `===`

```php
<?php
var_dump(0 == "a");        // PHP 8: false   (PHP 7: TRUE! "a" became 0)
var_dump("1" == 1);        // true  (string "1" juggled to int 1)
var_dump("abc" == 0);      // PHP 8: false   (PHP 7: true)
var_dump(null == false);   // true
var_dump([] == false);     // true
var_dump("1e3" == "1000"); // true  (both read as the number 1000)
```

`==` converts types before comparing. `===` compares **type AND value** with no
conversion:

```php
<?php
var_dump("1" === 1);       // false (different types)
var_dump(1 === 1);         // true
```

**Rule:** in security-sensitive comparisons (tokens, passwords, flags) you want `===`.
Loose `==` is the root of real bugs.

### Magic hashes — a real authentication-bypass pattern

PHP reads strings like `"0e123..."` (all digits after `0e`) as **scientific notation =
0.0**. So two *different* hash strings can be "equal" under `==`:

```php
<?php
// Both of these md5 hashes start with 0e followed by only digits:
// md5("240610708") = "0e462097431906509019562988736854"
// md5("QNKCDZO")   = "0e830400451993494058024219903391"
var_dump(md5("240610708") == md5("QNKCDZO"));   // true !!  (both == 0e... == 0)
var_dump(md5("240610708") === md5("QNKCDZO"));  // false (strict is safe)
```

If a login does `if (md5($userInput) == $storedHash)` and the stored hash is a
"magic hash," an attacker can log in with a different password. The fix: `===`, and use
`hash_equals()` for comparing secrets (also constant-time, resists timing attacks):

```php
<?php
if (hash_equals($storedHash, md5($userInput))) { /* ok */ }
```

### `switch` uses loose comparison too

```php
<?php
$role = "0";          // imagine this came from user input
switch ($role) {
  case 0:  echo "admin\n"; break;   // "0" == 0 is true -> this matches!
  case 1:  echo "user\n";  break;
}
```

Keep `switch`'s loose matching in the back of your mind when auditing.

### Null coalescing & ternary (you'll see these everywhere)

```php
<?php
$user = $_GET['user'] ?? 'guest';     // use $_GET['user'] if set, else 'guest'
$label = $isAdmin ? "ADMIN" : "user"; // ternary
```

`??` is great because it doesn't warn when the key is missing. You'll read a lot of
`$_GET['x'] ?? ''` in real code.

---

## 6. Control structures

### if / elseif / else

```php
<?php
$score = 75;
if ($score >= 90) {
    echo "A\n";
} elseif ($score >= 70) {
    echo "B\n";
} else {
    echo "C\n";
}
```

PHP also has an **alternative syntax** that's common inside HTML templates — learn to
read it, because vulnerable templates are full of it:

```php
<?php $items = ['a','b']; ?>
<ul>
<?php foreach ($items as $i): ?>
    <li><?= $i ?></li>     <!-- <?= is shorthand for <?php echo -->
<?php endforeach; ?>
</ul>
```

`endif; endforeach; endwhile; endfor;` close the alternative-syntax blocks.

> `<?= $i ?>` echoing user input straight into HTML with no escaping = **XSS**. Note it.

### Loops

```php
<?php
for ($i = 0; $i < 3; $i++) { echo $i; }      // 012
echo "\n";

$i = 0;
while ($i < 3) { echo $i; $i++; }            // 012
echo "\n";

foreach (['x','y','z'] as $v) { echo $v; }   // xyz
echo "\n";

foreach (['a'=>1, 'b'=>2] as $key => $val) { // iterate key => value
    echo "$key=$val ";
}
echo "\n";

do { echo "once\n"; } while (false);         // body runs at least once
```

`break` leaves a loop; `continue` skips to the next iteration.

---

## 7. Functions

```php
<?php
function greet($name) {
    return "Hi, $name";
}
echo greet("Ada"), "\n";
```

Default parameters, and type declarations (optional but good):

```php
<?php
function power(int $base, int $exp = 2): int {
    return $base ** $exp;
}
echo power(3), "\n";       // 9
echo power(2, 10), "\n";   // 1024
```

### Scope — important for understanding globals

Variables inside a function are **local**. To reach outside variables you must pass them
in, or use `global` (avoid when you can):

```php
<?php
$count = 0;
function bump() {
    global $count;     // now refers to the outer $count
    $count++;
}
bump();
echo $count, "\n";     // 1
```

### Anonymous functions, arrow functions, callables

```php
<?php
$double = function ($n) { return $n * 2; };
echo $double(5), "\n";                 // 10

$triple = fn($n) => $n * 3;            // arrow fn (PHP 7.4+), auto-captures scope
echo $triple(5), "\n";                 // 15

// Many built-ins take a callable:
$nums = [1, 2, 3, 4];
$evens = array_filter($nums, fn($n) => $n % 2 === 0);
$squares = array_map(fn($n) => $n * $n, $nums);
print_r($squares);                     // [1,4,9,16]
```

**Security note — "variable functions":** PHP lets you call a function whose name is in
a variable: `$fn = "system"; $fn("whoami");`. If an attacker controls `$fn`, that's RCE.
You'll see `call_user_func($_GET['fn'], ...)` style bugs in CTFs.

---

## 8. Arrays (the workhorse)

Arrays in PHP are ordered maps — they act as both lists and dictionaries.

```php
<?php
// Indexed (list)
$users = ["ada", "alan", "grace"];
echo $users[0], "\n";               // ada
$users[] = "linus";                 // append

// Associative (map)
$person = ["name" => "Ada", "age" => 36];
echo $person["name"], "\n";         // Ada
$person["role"] = "admin";          // add/overwrite

// Nested / multidimensional
$data = [
    "users" => [
        ["id" => 1, "name" => "ada"],
        ["id" => 2, "name" => "alan"],
    ],
];
echo $data["users"][1]["name"], "\n";   // alan
```

Inspect arrays with `print_r()` (readable) or `var_dump()` (typed):

```php
<?php
print_r(["a" => 1, "b" => [2, 3]]);
```

### Array functions you'll use constantly

```php
<?php
$a = [3, 1, 2];
sort($a);                     // in-place sort -> [1,2,3]
echo count($a), "\n";         // 3
var_dump(in_array(2, $a));    // true
var_dump(array_search(2, $a));// index 1

$map = ["x" => 1, "y" => 2];
var_dump(array_key_exists("x", $map));  // true
var_dump(isset($map["x"]));             // true (but false if value is null!)
print_r(array_keys($map));              // ["x","y"]
print_r(array_values($map));            // [1,2]

$merged = array_merge([1,2], [3,4]);    // [1,2,3,4]
$sum = array_sum([1,2,3]);              // 6
$csv = implode(",", [1,2,3]);           // "1,2,3"
```

> `isset()` vs `array_key_exists()`: `isset()` returns **false** when the key exists but
> its value is `null`. That difference causes real logic bugs — note which one code uses.

### Superglobals are arrays

This is the bridge to the web chapter: all user input arrives in arrays.

```php
// $_GET["id"], $_POST["user"], $_COOKIE["session"], $_SERVER["HTTP_USER_AGENT"] ...
```

They behave exactly like the associative arrays above — which means every array skill
you just learned applies directly to handling (and attacking) user input.

---

## 9. Putting the fundamentals together

A tiny program that uses most of this chapter — a password strength scorer:

```php
<?php
function scorePassword(string $pw): array {
    $score = 0;
    $notes = [];

    if (strlen($pw) >= 12) { $score += 2; } else { $notes[] = "too short"; }
    if (preg_match('/[A-Z]/', $pw)) { $score += 1; } else { $notes[] = "add uppercase"; }
    if (preg_match('/[0-9]/', $pw)) { $score += 1; } else { $notes[] = "add a digit"; }
    if (preg_match('/[^a-zA-Z0-9]/', $pw)) { $score += 1; } else { $notes[] = "add a symbol"; }

    $common = ["password", "123456", "qwerty", "letmein"];
    if (in_array(strtolower($pw), $common, true)) {
        $score = 0;
        $notes[] = "this is a top-common password";
    }

    return ["score" => $score, "max" => 5, "notes" => $notes];
}

$result = scorePassword("Hunter2!longpass");
print_r($result);
```

Here you can see: a typed function, string functions, `preg_match` (regular
expressions), arrays, strict `in_array`, and returning structured data. That's the
foundation.

---

## Checkpoint

You should now be able to:
- [ ] Write and run a PHP script from the command line.
- [ ] Explain the difference between `'single'` and `"double"` quotes.
- [ ] Explain why `==` is dangerous and when to use `===` / `hash_equals`.
- [ ] Describe what a "magic hash" is and how it bypasses `==`.
- [ ] Use arrays (indexed, associative, nested) and the common array functions.
- [ ] Read the `<?= ?>` / `foreach: endforeach;` template syntax.

Now continue to [`02-php-and-the-web.md`](02-php-and-the-web.md), where PHP starts
talking to the outside world — and where security really begins.

Practice: do **Section 1** of [`practice/practice-sheet.md`](practice/practice-sheet.md).
