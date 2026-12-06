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

## Day 02

a) 

```haskell
cat day02.txt | rhci -i -c 'sum 
    . map (\x -> if (x <= 0) then (x + 6) else x)
    . uncurry (zipWith (-))
    . (&&& (0:)) id
    . map (fromJust . (flip elemIndex) "roygbv")
    . head
    . lines'
```

ran in **78.04ms** with **rhci 1.1.0**

b)

```haskell
cat day02.txt | rhci -i -c 'sum 
    . map (\x -> if (x <= 0) then (x + 6) else x)
    . uncurry (zipWith (-))
    . (&&& (6:)) id
    . reverse
    . sort
    . map (fromJust . (flip elemIndex) "xoygbvr")
    . head
    . lines'
```

ran in **113.31ms** with **rhci 1.1.0**

## Day 03

a)

```haskell
cat day03.txt | rhci -i -c 'sum
    . (\((xs,ys),(pl,ps)) ->
        [ 1 |
            p <- pl,
            let x = p `mod` xs,
            let y = p `div` xs,
            y+1 /= ys,
            x+1 /= xs,
            x2 <- [x+1..xs-1],
            let y2 = y + x2 - x,
            y2 < ys,
            Data.Set.member (x2 + xs * y) ps,
            Data.Set.member (x2 + xs * y2) ps,
            Data.Set.member (x + xs * y2) ps
        ])
    . second ((&&& Data.Set.fromList) id . catMaybes . concat)
    . (\((xs, ys), ls) ->
        ((xs, ys)
        , zipWith
            (\l y ->
                zipWith
                    (\e x -> if e == '"'#'"' then Just (x + y * xs) else Nothing)
                    l
                    [0..])
            ls
            [0..]))
    . (&&& id) (\x -> (length $ head x, length x))
    . lines'
```

ran in **1.09s** with **rhci 1.1.0**

b)

```haskell
cat day03.txt | rhci -i -c 'sum
    . (\((xs,ys),(pl,ps)) ->
        [ 1 | 
            p <- pl,
            let x = p `mod` xs,
            let y = p `div` xs,
            y+1 /= ys,
            x+1 /= xs,
            x2 <- [x+1..xs-1],
            y2 <- [y..ys-1],
            let dx = x2 - x,
            let dy = y2 - y,
            y2 + dx < ys,
            x2 - dy - dx >=0,
            Data.Set.member (x2 + xs * y2) ps,
            Data.Set.member (x2 - dy + xs * (y2 + dx)) ps,
            Data.Set.member (x2 - dy - dx + xs * (y2 + dx - dy)) ps
        ])
    . second ((&&& Data.Set.fromList) id . catMaybes . concat)
    . (\((xs, ys), ls) ->
        ((xs, ys)
        , zipWith
            (\l y ->
                zipWith
                    (\e x -> if e == '"'#'"' then Just (x + y * xs) else Nothing)
                    l
                    [0..])
            ls
            [0..]))
    . (&&& id) (\x -> (length $ head x, length x))
    . lines'
```

ran in **38.46s** with **rhci 1.1.0**

## Day 04

a)

```haskell
cat day04.txt | rhci -i -c 'sum
    . map
        (length
        . fromJust
        . find (all isJust)
        . map
            (map
                (foldM
                    (\l n ->
                        if n == l || l == '"'?'"'
                        then Just n
                        else
                            if n == '"'?'"'
                            then Just l
                            else Nothing)
                    '"'?'"'))
        . (\f l -> map (f l) [1..length l])
            (fix
                (\rec r i ->
                    if length r < i
                    then (take i (map pure r ++ repeat []))
                    else zipWith (:) (take i r) (rec (drop i r) i))))
    . lines'
```

ran in **778.74ms** with **rhci 1.1.0**

ran in **641.41ms** with **rhci 1.2.0**

b)

```haskell
cat day04.txt | rhci -i -c 'length
    . fromJust
    . find (all isJust)
    . map
        (map
            (foldM
                (\l n ->
                    if n == l || l == '"'?'"'
                    then Just n
                    else
                        if n == '"'?'"'
                        then Just l
                        else Nothing)
                '"'?'"'))
    . (\f l -> map (f l) [1..length l])
        (fix
            (\rec r i ->
                if length r < i
                then (take i (map pure r ++ repeat []))
                else zipWith (:) (take i r) (rec (drop i r) i)))
    . concat
    . lines'

```

ran in **???** with **rhci 1.1.0**: more than 10minutes -> improved performance in **rhci 1.2.0**

ran in **168.36s** with **rhci 1.2.0**

## Day 05

a)

```haskell
cat day05.txt | rhci -i -c 'sum
    . Data.Set.fromList
    . map (foldl (\o f -> f o) 0)
    . map (catMaybes . reverse)
    . (\f l -> concat $ map (f l) $ concat $ map (f l) $ map pure l)
        (\l (x:xs) -> if isNothing x then [(x:xs)] else map (:(x:xs)) l)
    . (Nothing:)
    . map pure
    . map (\b -> case b of
        [_, d, _] -> (\i o -> if o == 0 then i else 10 * o + i) (read [d] :: Int)
        [_, '"'/'"', d, _] -> (\o -> o `div` (read [d] :: Int))
        [_, '"'*'"', d, _] -> (\o -> o * (read [d] :: Int))
        [_, '"'b'"', _, _, _, _] -> (\o -> o `div` 10)
        [_, _, _, _, _] ->
            foldl (\o n -> o * 10 + n) 0
            . reverse
            . fix (\rec r ->
                if r < 8 then [r] else (r `mod` 8):rec (r `div` 8))
        [_, fr, _, _, to, _] ->
            (\fr to ->
                foldl (\o n -> o * 10 + (if n == fr then to else n)) 0
                . reverse
                . fix (\rec r -> if r < 10 then [r] else (r `mod` 10):rec (r `div` 10)))
                (read [fr] :: Int)
                (read [to] :: Int))
    . (fix (\rec r -> case r of
        []       -> [[]]
        ('"' '"':rs) -> []:rec rs
        (r  :rs) -> (\(l:ls) -> (r:l):ls) $ rec rs))
    . head
    . lines'
```

ran in **503.97ms** with **rhci 1.2.0**

ran in **245.27ms** with **rhci 1.3.0**

b)

```haskell
cat day05.txt | rhci -i -c 'sum
    . (fix
        (\rec t n fs ->
            if null n
            then t
            else
                (\(x:xs) ->
                    (\t2 ->
                        rec
                            t2
                            (Data.Set.difference
                                (Data.Set.fromList ((map (\f -> f x) fs) ++ xs))
                                t2)
                            fs)
                        (Data.Set.insert x t))
                    (Data.Set.toList n)))
        Data.Set.empty
        (Data.Set.fromList [0])
    . map (\f -> (\x -> if f x > 9999 then x else f x))
    . map (\b -> case b of
        [_, d, _] -> (\i o -> if o == 0 then i else 10 * o + i) (read [d] :: Int)
        [_, '"'/'"', d, _] -> (\o -> o `div` (read [d] :: Int))
        [_, '"'*'"', d, _] -> (\o -> o * (read [d] :: Int))
        [_, '"'b'"', _, _, _, _] -> (\o -> o `div` 10)
        [_, _, _, _, _] ->
            foldl (\o n -> o * 10 + n) 0
            . reverse
            . fix (\rec r ->
                if r < 8 then [r] else (r `mod` 8):rec (r `div` 8))
        [_, fr, _, _, to, _] ->
            (\fr to ->
                foldl (\o n -> o * 10 + (if n == fr then to else n)) 0
                . reverse
                . fix (\rec r -> if r < 10 then [r] else (r `mod` 10):rec (r `div` 10)))
                (read [fr] :: Int)
                (read [to] :: Int))
    . (fix (\rec r -> case r of
        []       -> [[]]
        ('"' '"':rs) -> []:rec rs
        (r  :rs) -> (\(l:ls) -> (r:l):ls) $ rec rs))
    . head
    . lines'
```

**oom crash** with **rhci 1.2.0**: a GC bug in rhci 1.2.0 -> fixed in rhci 1.3.0

ran in **9.5m** with **rhci 1.3.0**
