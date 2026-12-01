# Advent of Code 2026 in Haskell (rhci)

## About

Almost 9 years ago I challenged myself to create
[snake](https://github.com/beleon/snake) in C and ncurses by
only using the man pages. It was a fun learning challenge.

For this Advent of Code I want to revisit the idea and do
something similar: solve every Advent of Code day in Haskell
using only my existing Haskell knowledge,
[rhci](https://github.com/beleon/rhci), offline
hoogle. My goals:

- have fun solving the challenges
- a break from my usual AI heavy coding workflow
- learning about rhci performance
- learning about rhci stability

## Day 01

a)

```haskell
cat day01.txt | rhci -i -c 'product
    . take 3
    . map fst
    . sortOn (negate . snd)
    . map ((&&&) head length)
    . group
    . sort
    . map (read :: String -> Int) 
    . lines'
```

ran in **747.82ms** with **rhci 1.1.0**

b)

```haskell
cat day01.txt | rhci -i -c 'product
    . take 3
    . map fst
    . sortOn snd
    . map ((&&&) head length)
    . group
    . sort
    . map (read :: String -> Int) 
    . lines'
```

ran in **753.72ms** with **rhci 1.1.0**
