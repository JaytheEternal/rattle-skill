---
name: rattle
description: Write, fix or review programs in Rattle (.rt files), Anthropic's Rust-like language. Use it whenever a task mentions Rattle, Open Rattle, rattle.exe or a .rt file.
---

# Writing Rattle

Rattle looks like Rust, and most ordinary Rust works. This page holds what is DIFFERENT, and the mistakes that were really made. Everything here was compiled and run on Windows, unless it says otherwise.

## Always

1. The first line of every program is `#![dialect(Rust)]`. Without it the program still compiles, but sums and list positions are not checked: `1 - 9` in a `u64` silently gives 18446744073709551608.
2. Standard library only. There are no crates: no `rand`, no `serde`, no `regex`.
3. The compiler NEVER warns. An unused variable or an ignored `Result` passes without a word, so look for them yourself. Use `?`, `match` or `expect` on every `Result`.
4. Nothing is proved on Windows. A program is only as right as its tests.
5. In someone else's code, keep to the habits of the file: its line length, a `///` comment on each new function that says what it promises, whole words as names.

## How to work

1. Say in one or two lines what the program must do, and which input could break it.
2. Write the smallest version that runs. Build it. Then add one thing at a time.
3. Read the FIRST error only, fix it, build again. Later errors are often caused by the first.
4. Try the edges: an empty list, 0, the largest number, a missing file, two lists of different length.
5. Done means: it built, it ran, and you saw the right output. If you could not run it, say so plainly.

Use the build command that the task gives. With no way to build, hand over the code and write "not compiled" on top.

## Mistakes to expect

| Mistake | What happens | Do this |
|---|---|---|
| `a - b` in `u64` when b can be larger | Stops: attempt to subtract with overflow | Compare first, or `checked_sub`, `saturating_sub`, `abs_diff` |
| `0..v.len() - 1` on an empty list | Stops, same reason | `for x in &v`, or `v.windows(2)` |
| `v[i]` with `i: u64` | expected `usize`, found `u64` | `v[i as usize]` |
| `x as u8` on a number that is too big | Cut off, no message | `u8::try_from(x)` |
| `a * b` that can pass `u64::MAX` | Stops | Multiply as `u128`, then convert back |
| Going through two lists together with `zip` | Ends at the shorter one, no message | Compare the lengths first, return an error |
| `v.push(..)` inside a loop over `v` | mutably borrowed while already borrowed | Collect in a second list, `extend` afterwards |
| Using `v` after `let w = v;` | this value may have been moved | `&v` or `v.clone()` |
| `[0; n]` with `n` from the running program | nothing named `n` is in scope | `vec![0; n]` |
| A huge array like `[0_u64; 2_000_000]` | Ends without a message | `vec![0; 2_000_000]` |
| Changing a list inside the `println!` that shows it | Accepted, unlike Rust, and shows the list AFTER the change | Change first, print after |
| Splitting a Windows file at `'\n'` | A `\r` stays at the end | `text.lines()` |
| Order of a `HashMap` in a report | Not something to rely on | `BTreeMap`, or sort a `Vec` |

A program that ends with code -1073741795 stopped at a failed check or a `panic!`: the reason and line are on standard error. Code -2147483645 means that the stack is full, with no message.

## A whole program, built and run

```rust
#![dialect(Rust)]

use std::collections::BTreeMap;

/// Pairs each name with its points. Lists of different length are an error, not a shorter answer.
fn pair(names: &[&str], points: &[u64]) -> Result<BTreeMap<String, u64>, String> {
    if names.len() != points.len() {
        return Err(format!("{} names, but {} points", names.len(), points.len()));
    }
    let mut table = BTreeMap::new();
    for (name, value) in names.iter().zip(points) {
        let sum = table.entry(name.to_string()).or_insert(0_u64);
        *sum = sum.checked_add(*value).ok_or(format!("the points of {name} are too large"))?;
    }
    Ok(table)
}

fn main() {
    println!("{:?}", pair(&["tea", "ant", "tea"], &[3, 5, 4]));
    println!("{:?}", pair(&["tea"], &[]));
    println!("{:?}", pair(&["tea", "tea"], &[u64::MAX, 1]));
}
```

It prints:

```
Ok({"ant": 5, "tea": 7})
Err("1 names, but 0 points")
Err("the points of tea are too large")
```

## Before you hand over

- Is `#![dialect(Rust)]` the first line?
- Is every `Result` used?
- Can any `-` go below zero, or any `*` get too large?
- What happens with an empty list, and with lists of different length?
- Did you build and run it, and does the answer say so honestly?
