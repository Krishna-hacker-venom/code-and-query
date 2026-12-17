# $\color{#00ADD8}{\textbf{Go Pointers: An Interactive Field Guide}}$

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Hacker-ff6b9d?style=for-the-badge)
![Interactive](https://img.shields.io/badge/Interactive-Quizzes%20%2B%20Labs-7ee787?style=for-the-badge)
![Topic](https://img.shields.io/badge/Topic-Memory%20%26%20Pointers-b388ff?style=for-the-badge)

*For developers who want to write correct code, and for hackers who want to understand how memory bugs actually happen.*

### $\color{#b388ff}{\textbf{Colour legend}}$

| Colour | Meaning |
|:--:|---|
| $\color{#4cc9f0}{\textbf{Concept}}$ | Core concept: read and understand |
| $\color{#f9c80e}{\textbf{Quiz or Trap}}$ | Predict-the-output quiz, or a gotcha to watch for |
| $\color{#2ea043}{\textbf{Safe}}$ | Safe / correct / good practice |
| $\color{#ff5370}{\textbf{Danger}}$ | Danger / bug / attacker's view |
| $\color{#b388ff}{\textbf{Challenge}}$ | Challenge: write code yourself |
| $\color{#ff9e3d}{\textbf{Tool}}$ | Tool or command to run |

---

## $\color{#4cc9f0}{\textbf{How to use this note}}$

This note is **interactive**. Every section has three parts:

1. $\color{#4cc9f0}{\textbf{Read}}$: a short explanation with a picture.
2. $\color{#f9c80e}{\textbf{Predict}}$: a quiz. Write down your answer *before* you open the answer.
3. $\color{#ff9e3d}{\textbf{Run}}$: copy the code into the [Go Playground](https://go.dev/play/) (no install) or into a local file and `go run main.go`. Change one thing and see what breaks.

> [!TIP]
> Click a line like **"Answer"** to expand it. Cover it with your hand until you have guessed.

Track your progress by ticking boxes (works in GitHub, VS Code preview, Obsidian, Typora):

- [ ] $\color{#4cc9f0}{\textbf{1.}}$ Memory mental model
- [ ] $\color{#4cc9f0}{\textbf{2.}}$ `&` and `*`
- [ ] $\color{#4cc9f0}{\textbf{3.}}$ Go copies everything
- [ ] $\color{#ff5370}{\textbf{4.}}$ `nil`
- [ ] $\color{#4cc9f0}{\textbf{5.}}$ Structs and methods
- [ ] $\color{#4cc9f0}{\textbf{6.}}$ Stack vs heap (escape analysis)
- [ ] $\color{#4cc9f0}{\textbf{7.}}$ Slices, maps, strings: the hidden pointers
- [ ] $\color{#ff5370}{\textbf{8.}}$ Classic gotchas
- [ ] $\color{#ff5370}{\textbf{9.}}$ Hacker's lens: `unsafe`, layout, aliasing
- [ ] $\color{#b388ff}{\textbf{10.}}$ Challenges
- [ ] $\color{#f9c80e}{\textbf{11.}}$ Final exam

> [!NOTE]
> All outputs below were worked out by hand. Run them yourself; if your output differs, that difference is the lesson. (Memory addresses like `0xc000012345` will always differ between runs and machines.)

---

## $\color{#4cc9f0}{\textbf{1. The mental model: memory is a long street of numbered mailboxes}}$

Your program's memory is a huge row of boxes. Each box holds **1 byte** and has a **number**, its *address*.

```
address:   0x1000  0x1001  0x1002  0x1003  0x1004  0x1005 ...
         +-------+-------+-------+-------+-------+-------+
         |  ...  |  30   |   0   |   0   |   0   |  ...  |
         +-------+-------+-------+-------+-------+-------+
                  \_______________  ______________/
                                  \/
                        `age := 30` (an int32 uses 4 boxes)
```

- A **variable** is a name for some boxes that hold a value.
- A **pointer** is a variable whose value is *the address of another variable*.
- On a 64-bit machine, every pointer is **8 bytes**, no matter what it points to.

```
   age  (int)                   p  (*int)
 +--------+                   +--------------+
 |   30   |  <--------------- | 0xc000012345 |
 +--------+   "points to"     +--------------+
 at 0xc000012345              at some other address
```

Think of it like this:

| Real life | Go |
|---|---|
| A house | a value (`30`) |
| The street address written on paper | a pointer (`&age`) |
| Driving to that address and looking inside | dereferencing (`*p`) |
| "No address written" (blank paper) | `nil` |

**Why does it matter?**

> [!TIP]
> **Developer:** pointers let you share and modify data without copying it, and let you say "no value" (`nil`).

> [!CAUTION]
> **Hacker:** almost every memory-corruption bug ever found is "someone used an address they should not have" (wrong address, stale address, or attacker-chosen address). If you understand pointers, you understand the bug class.

---

## $\color{#4cc9f0}{\textbf{2. The two operators: \& and *}}$

| Syntax | Read it as | Meaning |
|---|---|---|
| `&x` | "address of x" | make a pointer to `x` |
| `*p` | "value at p" | follow the pointer (dereference) |
| `*int` | "pointer to int" | a **type** (the `*` here is part of the type name) |

```go
package main

import "fmt"

func main() {
	age := 30
	p := &age // p has type *int

	fmt.Println(age) // 30
	fmt.Println(p)   // 0xc000012345  (varies)
	fmt.Println(*p)  // 30

	*p = 31          // write THROUGH the pointer
	fmt.Println(age) // 31  <- age changed, we never touched 'age' by name
}
```

The key idea: `p` and `age` are **two ways to reach the same box**. This is called *aliasing*.

### $\color{#f9c80e}{\textbf{Predict 2.1}}$

```go
a := 10
b := a
p := &a
*p = 20
fmt.Println(a, b, *p)
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`20 10 20`

`b := a` made a **copy** of the value, so `b` is its own box and stays `10`. `p` points to `a`'s box, so writing `*p = 20` changes `a`.
</details>

### $\color{#f9c80e}{\textbf{Predict 2.2}}$

```go
x := 5
p := &x
q := p
*q = 9
fmt.Println(x, *p, p == q)
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`9 9 true`

`q := p` copies the **address**, so `p` and `q` point to the same box. Pointers are comparable: `p == q` is true when they hold the same address.
</details>

### $\color{#b388ff}{\textbf{Your turn}}$
- [ ] Print `&age` and `&b` side by side. Are the addresses close together?
- [ ] Add `pp := &p` and print `**pp`. (A pointer to a pointer: `**int`.) What do you get?

---

## $\color{#4cc9f0}{\textbf{3. Go copies everything (pass by value)}}$

> [!IMPORTANT]
> **Rule: in Go, every assignment and every function call copies the value.** There is no pass-by-reference. A pointer is just a *small value that happens to be an address*, so copying a pointer lets two places reach the same data.

Before and after, in colour:

```diff
- func addOneBroken(n int) { n++ }    // changes a private copy: caller sees nothing
+ func addOne(n *int)      { *n++ }   // follows the address: caller sees the change
```

```go
func addOneBroken(n int) { n++ }     // changes a private copy
func addOne(n *int)      { *n++ }    // follows the address, changes the original

func main() {
	v := 1
	addOneBroken(v)
	fmt.Println(v) // 1
	addOne(&v)
	fmt.Println(v) // 2
}
```

Picture the call `addOneBroken(v)`:

```
main's v:  [ 1 ]        addOneBroken's n:  [ 1 ] -> becomes [ 2 ] and is thrown away
```

and `addOne(&v)`:

```
main's v:  [ 1 ] <------ addOne's n: [ 0xc0000a0000 ]   *n++ edits main's box
```

### $\color{#4cc9f0}{\textbf{The classic: swap}}$

```go
func swap(a, b *int) {
	*a, *b = *b, *a
}
```

### $\color{#f9c80e}{\textbf{Predict 3.1: the pointer itself is also a copy}}$

```go
func reassign(p *int) {
	y := 99
	p = &y // changes only the LOCAL copy of the pointer
}

func main() {
	x := 1
	reassign(&x)
	fmt.Println(x)
}
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`1`

Inside `reassign`, `p` is a *copy* of the address. Pointing the copy somewhere else does not affect the caller. To change `x`, you must write through the pointer: `*p = 99`.
</details>

### $\color{#b388ff}{\textbf{Your turn}}$
- [ ] Write `func double(n *int)` that doubles the caller's number.
- [ ] Write `func swap` as above and test it with `a, b := 1, 2`.

---

## $\color{#ff5370}{\textbf{4. nil: the pointer that points nowhere}}$

A pointer's **zero value** is `nil`. It means "no address".

```go
var p *int
fmt.Println(p == nil) // true
fmt.Println(*p)       // PANIC
```

```
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation ...]
```

Following a `nil` pointer is the single most common Go crash. Guard against it:

```go
func nameLen(u *User) int {
	if u == nil {
		return 0
	}
	return len(u.Name)
}
```

**Using `nil` on purpose** ("optional value"):

```go
type Config struct {
	Timeout *int // nil = "not set", 0 = "set to zero"
}
```

> [!CAUTION]
> **Hacker's lens.** In C, dereferencing `NULL` is undefined behaviour and sometimes exploitable. In Go it is a *defined*, catchable panic, so for attackers the usual result is a **denial of service**: a nil dereference in a request handler that nobody `recover()`s can crash the whole server. When reviewing Go code, look for pointers coming from JSON/DB/map lookups that are used without a nil check.

### $\color{#f9c80e}{\textbf{Predict 4.1}}$

```go
var u *User // type User struct{ Name string }
fmt.Println(u.Name)
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

Panic (nil pointer dereference). `u.Name` is shorthand for `(*u).Name`, and `*u` follows a nil address.
</details>

---

## $\color{#4cc9f0}{\textbf{5. Pointers and structs}}$

For structs, Go lets you skip the `*`: `p.Field` is automatic shorthand for `(*p).Field`.

```go
type User struct {
	Name  string
	Admin bool
}

func promoteCopy(u User)  { u.Admin = true } // edits a copy: useless
func promote(u *User)     { u.Admin = true } // edits the original

func main() {
	alice := User{"Alice", false}
	promoteCopy(alice)
	fmt.Println(alice.Admin) // false
	promote(&alice)
	fmt.Println(alice.Admin) // true

	fmt.Println(&alice) // &{Alice true}   (fmt shows pointers-to-struct this way)
}
```

### $\color{#4cc9f0}{\textbf{Value receiver vs pointer receiver}}$

```go
func (u User) Greeting() string { return "Hi " + u.Name } // gets a copy
func (u *User) Promote()        { u.Admin = true }        // gets the address

alice.Promote() // Go quietly rewrites this as (&alice).Promote()
```

**When to use a pointer (rule of thumb):**

| $\color{#ff9e3d}{\textbf{Use a pointer when...}}$ | $\color{#4cc9f0}{\textbf{Use a plain value when...}}$ |
|---|---|
| the function must **modify** the original | it is small and read-only (`int`, `Point`, `time.Time`) |
| the struct is **large** (avoid copying) | you want a guaranteed independent copy |
| you need to express "absent" with `nil` | |
| the type has other pointer-receiver methods (be consistent) | |

Creating pointers to structs, all equivalent:

```go
a := &User{Name: "Bob"}   // most common
b := new(User)            // zero User, returns *User
b.Name = "Bob"
```

### $\color{#f9c80e}{\textbf{Predict 5.1}}$

```go
users := []User{{"A", false}, {"B", false}}
for _, u := range users {
	u.Admin = true
}
fmt.Println(users[0].Admin)
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`false`. `u` is a **copy** of each element. Edit by index (`users[i].Admin = true`) or loop over `[]*User`.
</details>

---

## $\color{#4cc9f0}{\textbf{6. Where do variables live? Stack vs heap (escape analysis)}}$

In C, this is a famous bug (returning the address of a local variable, which dies when the function returns, leaving a **dangling pointer**):

```diff
- int* bad() { int x = 5; return &x; }   // C: dangling pointer, use-after-free-style bug
+ func newCounter() *int { c := 0; return &c }   // Go: safe, compiler moves c to the heap
```

In Go it is **perfectly safe**:

```go
func newCounter() *int {
	c := 0
	return &c // compiler sees c "escapes", puts it on the heap
}
```

The Go compiler does **escape analysis**: if a pointer to a variable outlives the function, the variable is allocated on the **heap** (managed by the garbage collector) instead of the **stack** (reclaimed automatically on return).

```
STACK  (fast, per-function, auto-freed)     HEAP  (shared, garbage collected)
+-------------------+                       +-----------+
| newCounter frame  |                       |  c = 0    | <- still alive after return
|   c  (moved ->)   |---------------------->|           |
+-------------------+                       +-----------+
```

**See it yourself:**

```powershell
go build -gcflags=-m main.go
```

You will see lines like `moved to heap: c`. The garbage collector frees the memory once nothing points at it, so **no dangling pointers and no manual `free`** in normal Go.

> [!CAUTION]
> **Hacker's lens.** This is why classic *use-after-free* and *double-free* bugs basically do not exist in safe Go. They come back only when you leave safe Go (`unsafe`, `cgo`, see section 9).

---

## $\color{#4cc9f0}{\textbf{7. The hidden pointers: slices, maps, strings}}$

Many Go types *contain* pointers internally. Knowing this explains most "weird" behaviour.

### $\color{#4cc9f0}{\textbf{Slice = a small struct (header) with a pointer}}$

```
s := []int{1, 2, 3}

  slice header (what s IS)           backing array (on the heap)
+-----------------------+           +---+---+---+
| ptr  -----------------+---------> | 1 | 2 | 3 |
| len  = 3              |           +---+---+---+
| cap  = 3              |
+-----------------------+
```

`t := s` copies the **header** (24 bytes on 64-bit), *not* the array. Both headers point at the same array.

```go
s := []int{1, 2, 3}
t := s
t[0] = 100
fmt.Println(s[0]) // 100  <- shared array

t = append(t, 4)  // cap was 3, so Go allocates a NEW array and copies
t[1] = 200
fmt.Println(s[1]) // 2    <- no longer shared!
```

### $\color{#f9c80e}{\textbf{Predict 7.1: why does the caller not see the append?}}$

```go
func addOne(s []int) {
	s = append(s, 1)
}

func main() {
	nums := []int{}
	addOne(nums)
	fmt.Println(len(nums))
}
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`0`. `s` is a copy of the header. `append` produced a new header (len 1) stored only in the local `s`. Fix: `return` the new slice (`nums = addOne(nums)`) or take `*[]int`.
</details>

### $\color{#4cc9f0}{\textbf{Other hidden pointers}}$

| Type | Inside it | Consequence |
|---|---|---|
| `map` | pointer to a hash table | passing a map shares it; callee changes are visible |
| `chan` | pointer to a channel object | same |
| `string` | pointer + length (read-only bytes) | copying a string is cheap; contents are immutable *by convention* |
| `interface` | (type, pointer to data) | see the nil gotcha in section 8 |
| `func` closure | pointer to captured variables | closures can alias variables |

You **cannot** take the address of a map element (`&m["k"]` is a compile error) because the map may move its entries when it grows.

---

## $\color{#ff5370}{\textbf{8. Classic gotchas (each one is a real-world bug)}}$

### $\color{#ff5370}{\textbf{Gotcha A: the "nil interface" trap}}$

```go
type MyErr struct{}
func (*MyErr) Error() string { return "boom" }

func mayFail() error {
	var e *MyErr = nil
	return e // an interface holding (type=*MyErr, value=nil)
}

func main() {
	fmt.Println(mayFail() == nil) // false !!!
}
```

An interface is only `nil` when **both** its type and value are nil. Here the type is set. **Fix:** `return nil` explicitly.

```diff
  func mayFail() error {
-     var e *MyErr = nil
-     return e
+     return nil
  }
```

### $\color{#ff5370}{\textbf{Gotcha B: pointer to a loop variable}}$

```go
var ptrs []*int
for i := 0; i < 3; i++ {
	ptrs = append(ptrs, &i)
}
for _, p := range ptrs {
	fmt.Print(*p, " ")
}
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

- Go **1.22 or newer** (module's `go` line is `1.22`+): `0 1 2` (each iteration gets its own `i`).
- Go **1.21 or older**: `3 3 3` (all pointers shared one `i`).

Check your version with `go version` and your `go.mod`.
</details>

### $\color{#ff5370}{\textbf{Gotcha C: the pointer to a copy}}$

```go
func find(users []User, name string) *User {
	for _, u := range users {
		if u.Name == name {
			return &u // BUG
		}
	}
	return nil
}
```

<details>
<summary><b>What is wrong and how to fix it?</b></summary>

`u` is a **copy** of the element, so the caller edits a copy and the slice never changes. Fix:

```diff
- for _, u := range users {
-     if u.Name == name { return &u }
- }
+ for i := range users {
+     if users[i].Name == name { return &users[i] }
+ }
```
</details>

### $\color{#ff5370}{\textbf{Gotcha D: pointer to a slice element that "moves"}}$

```go
s := []int{1}
p := &s[0]
s = append(s, 2) // cap was 1 -> new array
*p = 99
fmt.Println(s[0])
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`1`. `p` still points into the **old** array. The slice moved on to a new one. Never keep pointers into a slice you keep appending to.
</details>

---

## $\color{#ff5370}{\textbf{9. The hacker's lens: where Go's safety ends}}$

### $\color{#ff5370}{\textbf{9.1 What Go takes away from C}}$

| $\color{#ff5370}{\textbf{C pointer power}}$ | $\color{#2ea043}{\textbf{Go}}$ |
|---|---|
| Pointer arithmetic (`p + 1`) | **Not allowed** in safe Go |
| Cast any pointer to any type | **Not allowed** (type-checked) |
| Out-of-bounds array access | Runtime **panic** (bounds checks) |
| `free()` then use (UAF) | Garbage collector: not possible in safe Go |
| Uninitialised memory | Everything is **zero-initialised** |
| All of the above via `unsafe` / `cgo` | **Possible again**, and bugs return |

```go
arr := [4]int{1, 2, 3, 4}
i := 4
fmt.Println(arr[i]) // panic: runtime error: index out of range [4] with length 4
```

Same bug in C silently reads or writes neighbouring memory. That is the classic buffer overflow.

### $\color{#ff5370}{\textbf{9.2 The escape hatch: unsafe}}$

> [!WARNING]
> The `unsafe` package lets you do what C does. It is where memory-safety bugs in Go programs live. Experiment only in toy programs.

Safe, read-only exploration of how memory is laid out:

```go
package main

import (
	"fmt"
	"unsafe"
)

type Header struct {
	A uint8  // 1 byte
	B uint32 // 4 bytes, must sit at a multiple of 4
	C uint8  // 1 byte
}

func main() {
	var h Header
	fmt.Println("size   :", unsafe.Sizeof(h))       // 12  (not 6!)
	fmt.Println("B at   :", unsafe.Offsetof(h.B))    // 4
	fmt.Println("C at   :", unsafe.Offsetof(h.C))    // 8

	var p *int
	fmt.Println("pointer:", unsafe.Sizeof(p), "bytes") // 8 on 64-bit
}
```

```
offset: 0   1 2 3   4 5 6 7   8   9 10 11
        [A] [pad ]  [   B   ] [C] [pad  ]     <- padding bytes (alignment)
```

Padding matters for: binary protocols, file formats, reverse engineering, and **leaking uninitialised padding bytes** when you dump raw structs.

**Pointer arithmetic with `unsafe`:**

```go
arr := [4]int32{10, 20, 30, 40}
p := unsafe.Pointer(&arr[0])                 // generic address
second := (*int32)(unsafe.Add(p, 4))         // +4 bytes = next int32
fmt.Println(*second)                         // 20
```

Now the dangerous part. Change `4` to `16` and you read **past the end of the array**: whatever sits there. The compiler and runtime no longer protect you, so this is exactly a C-style out-of-bounds read. (Do this only in a toy program; with writes it can corrupt the heap.)

### $\color{#ff5370}{\textbf{9.3 Immutable strings are only a promise}}$

```go
b := []byte("hello")
s := unsafe.String(&b[0], len(b)) // zero-copy: s and b share memory (Go 1.20+)
b[0] = 'J'
fmt.Println(s) // Jello  <- a "constant" string changed!
```

A string is `(pointer, length)`. Without `unsafe` the compiler stops you from writing through it. With `unsafe`, you can break the guarantee. Real consequence: code that caches strings (map keys, auth tokens) while the underlying bytes get reused can corrupt itself or leak other users' data.

### $\color{#ff5370}{\textbf{9.4 Aliasing without unsafe (data leaks and logic bugs)}}$

```go
base := make([]int, 3, 10)  // len 3, cap 10: spare room!
a := append(base, 1)
b := append(base, 2)
fmt.Println(a[3], b[3])
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`2 2`

Both `append`s fit in the spare capacity, so **both write to the same slot** of the same array. `a` silently changed when `b` was created. In a server this becomes *request A's data showing up in request B's response* (a real class of bugs, usually when reusing buffers). Fix: copy explicitly, or limit the capacity with a full slice expression: `base[:3:3]`.
</details>

### $\color{#ff5370}{\textbf{9.5 Data races can break memory safety}}$

Go's safety assumes one writer at a time. Racing on **multi-word values** (slices, interfaces, strings) can produce a *torn* header (the new pointer with the old length, for example), which reads or writes out of bounds, even though you never imported `unsafe`.

```powershell
go test -race ./...      # detect races
go run -race main.go
```

### $\color{#ff5370}{\textbf{9.6 Checklist for reviewing Go code for pointer bugs}}$

- [ ] Any `unsafe`, `reflect` tricks, `cgo`, or assembly? Audit those first.
- [ ] Pointers from external input (JSON decode, DB scan, map lookups) used without nil checks?
- [ ] Slices shared across goroutines or requests (`append` aliasing, reused buffers)?
- [ ] Pointer to `range` variable or to an element of a slice that later grows?
- [ ] Interfaces returning typed-nil pointers?
- [ ] Mutexes or channels protecting shared pointer data?
- [ ] Is raw struct memory written to files/network (padding leaks)?

**Tools:** `go vet`, `go test -race`, `go build -gcflags=-m` (escape analysis), `staticcheck`, `go build -gcflags=all=-d=checkptr` (catches many invalid `unsafe.Pointer` uses at runtime), the `delve` debugger (`dlv`) to inspect real addresses.

---

## $\color{#b388ff}{\textbf{10. Challenges}}$

Try each one *before* opening the solution.

### $\color{#b388ff}{\textbf{Challenge 1: Reverse a linked list (Difficulty: Medium)}}$

A linked list is the purest use of pointers: each node holds the address of the next one.

```go
type Node struct {
	Val  int
	Next *Node // nil marks the end
}

func reverse(head *Node) *Node {
	// your code
}
```

```
before:  1 -> 2 -> 3 -> nil
after:   3 -> 2 -> 1 -> nil
```

<details>
<summary><b>Hint</b></summary>

Keep three pointers: `prev` (starts `nil`), `cur` (starts `head`), `next` (saved *before* you overwrite `cur.Next`).
</details>

<details>
<summary><b>Solution</b></summary>

```go
func reverse(head *Node) *Node {
	var prev *Node
	cur := head
	for cur != nil {
		next := cur.Next // save the rest of the list
		cur.Next = prev  // flip the arrow
		prev = cur       // advance prev
		cur = next       // advance cur
	}
	return prev // new head
}
```

Test it:

```go
head := &Node{1, &Node{2, &Node{3, nil}}}
for n := reverse(head); n != nil; n = n.Next {
	fmt.Print(n.Val, " ")
}
// 3 2 1
```
</details>

### $\color{#b388ff}{\textbf{Challenge 2: Optional field (Difficulty: Easy)}}$

Write `func ptr[T any](v T) *T` that returns a pointer to a copy of any value, so you can write `Config{Timeout: ptr(30)}`.

<details>
<summary><b>Solution</b></summary>

```go
func ptr[T any](v T) *T { return &v }
```

(`v` escapes to the heap, which is safe in Go.)
</details>

### $\color{#f9c80e}{\textbf{Challenge 3: Predict, then run (Difficulty: Easy)}}$

```go
type Counter struct{ n int }

func (c Counter)  IncValue() { c.n++ }
func (c *Counter) IncPtr()   { c.n++ }

func main() {
	c := Counter{}
	c.IncValue()
	c.IncValue()
	c.IncPtr()
	fmt.Println(c.n)
}
```

<details>
<summary><b>Answer</b> (click to reveal)</summary>

`1`. Only `IncPtr` modifies the real `c`.
</details>

---

## $\color{#f9c80e}{\textbf{11. Final exam (6 questions)}}$

Write your answers on paper, then check.

**Q1.** What does `&x` give you and what does `*p` give you?
**Q2.** Why does `func f(n int) { n = 5 }` not change the caller's variable?
**Q3.** Is it safe to `return &localVar` in Go? Why?
**Q4.** `var p *int; *p = 1`: what happens?
**Q5.** `a := []int{1,2,3}; b := a; b[0] = 9`: what is `a[0]`? Why?
**Q6.** Name two ways a Go program can still have memory-corruption bugs even though it has a garbage collector and bounds checks.

<details>
<summary><b>Answers and score</b></summary>

1. `&x` is the address of `x` (a pointer, type `*T`); `*p` is the value stored at the address `p` holds.
2. Arguments are copied; `n` is a separate box.
3. Yes. Escape analysis moves the variable to the heap, and the GC keeps it alive while referenced.
4. Runtime panic: nil pointer dereference.
5. `9`. `b` is a copy of the slice header, and both headers point to the same backing array.
6. Any two of: `unsafe`/`reflect` misuse, `cgo` (C code), assembly, data races on multi-word values, plus logic bugs from aliasing (shared buffers/`append`).

**Score:**

| Score | Result |
|:--:|---|
| $\color{#2ea043}{\textbf{6}}$ | You think in addresses now. |
| $\color{#f9c80e}{\textbf{4-5}}$ | Re-read sections 3 and 7. |
| $\color{#ff5370}{\textbf{0-3}}$ | Redo the Predict boxes and run the code. |
</details>

---

## $\color{#ff9e3d}{\textbf{Cheat sheet}}$

```go
p := &x        // pointer to x            (type *T)
v := *p        // read through pointer
*p = 1         // write through pointer
var p *T       // nil pointer
p == nil       // check before using
new(T)         // *T pointing at a zero T
&T{...}        // *T pointing at a filled struct
p.Field        // auto-deref for structs   == (*p).Field
```

| | Remember |
|:--:|---|
| $\color{#4cc9f0}{\textbf{Concept}}$ | Go always **copies**, and a pointer is a copied address |
| $\color{#ff5370}{\textbf{Danger}}$ | `nil` deref = panic (DoS) |
| $\color{#4cc9f0}{\textbf{Concept}}$ | Slice/map/string/interface **contain** pointers |
| $\color{#2ea043}{\textbf{Safe}}$ | No pointer arithmetic, unless `unsafe` |
| $\color{#2ea043}{\textbf{Safe}}$ | Returning `&local` is fine (heap escape) |
| $\color{#f9c80e}{\textbf{Trap}}$ | `range` gives a **copy**: use `&s[i]` |
| $\color{#f9c80e}{\textbf{Trap}}$ | Typed-nil in an interface is **not** `== nil` |
| $\color{#ff5370}{\textbf{Danger}}$ | `unsafe` + `cgo` + data races = where the real memory bugs live |

## $\color{#2ea043}{\textbf{Where to go next}}$

- Official: [A Tour of Go: Pointers](https://go.dev/tour/moretypes/1), [Go Slices: usage and internals](https://go.dev/blog/slices-intro), [The Go Memory Model](https://go.dev/ref/mem)
- Try: write your own `Stack` and `Queue` with pointers, then read the `container/list` source in the standard library.
- Security practice: read about Go's `unsafe` rules (`go doc unsafe.Pointer`) and run `go vet` and `-race` on a project you own.
