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

## Day 06

a)

```haskell
cat day06.txt | rhci -i -c '(\(m, l, g, g2) -> fst $ (!!(l `div` 2)) $ sortOn snd $ Data.Map.toList g)
    . (\(m, l, g, g2) ->
        (fix
            (\cur (x:xs) g g2 ->
                (\(g21, g22, ys) ->
                    if Data.Map.size g21 == l
                    then (m, l, g21, g22)
                    else cur ys g21 g22)
                   ((\mns ->
                       maybe
                           (g, g2, xs ++ [x])
                           (\ns ->
                               if length ns < 2
                               then (g, g2, xs ++ [x])
                               else 
                                   if length ns == 4
                                   then (g, g2, xs)
                                   else ((\(g21, g22) -> (g21, g22, xs)) $ foldl (
                                       \(g21, g22) n ->
                                           (\fn ->
                                               (\(en, posx) ->
    					       (\dist ->
                                                       if abs dist == 1
    					           then
    					               (if isNothing (Data.Map.lookup (posx + l) g2)
    					               then (Data.Map.insert en (posx + l + dist) $ Data.Map.insert n (posx + l) g21, Data.Map.insert (posx + l + dist) en $ Data.Map.insert (posx + l) n g22)
    					               else (Data.Map.insert en (posx - l + dist) $ Data.Map.insert n (posx - l) g21, Data.Map.insert (posx - l + dist) en $ Data.Map.insert (posx - l) n g22))
    					           else
    					               (if isNothing (Data.Map.lookup (posx + 1) g2)
    					               then (Data.Map.insert en (posx + 1 + dist) $ Data.Map.insert n (posx + 1) g21, Data.Map.insert (posx + 1 + dist) en $ Data.Map.insert (posx + 1) n g22)
    					               else (Data.Map.insert en (posx - 1 + dist) $ Data.Map.insert n (posx - 1) g21, Data.Map.insert (posx - 1 + dist) en $ Data.Map.insert (posx - 1) n g22)))
    					           ((fromJust $ Data.Map.lookup fn g) - posx))
    					       (head $ Data.Set.toList (Data.Set.difference (Data.Set.intersection (fromJust $ Data.Map.lookup n m) (fromJust $ Data.Map.lookup fn m)) (Data.Set.singleton x)), fromJust $ Data.Map.lookup x g))
                                               (fromJust $ find (\nx -> any (\ny -> ny /= x && any (\nz -> nz == n) (fromJust $ Data.Map.lookup ny m)) (fromJust $ Data.Map.lookup nx m)) ns)) (g, g2) (Data.Set.toList $ Data.Set.difference (fromJust $ Data.Map.lookup x m) (Data.Set.fromList ns))))
                           mns)
                       ((Data.Map.lookup x g) >>= (\pos -> pure $ catMaybes $ map (\pos2 -> Data.Map.lookup pos2 g2) [pos + 1, pos - 1, pos + l, pos - l])))))
            (Data.Map.keys m)
            g
            g2)
    . (\(m, (p, (n1:ns))) ->
        (\l ->
            (\g ->
                ( m
                , l
                , g
                , Data.Map.fromList $ map (\(a, b) -> (b,a)) $ Data.Map.toList g
                ))
            
            (Data.Map.fromList
                [ (p, 0)
                , (n1, 1)
                , ( fromJust $ find
                      (\nx -> any (\ny -> ny /= p && any (\nz -> nz == n1) (fromJust $ Data.Map.lookup ny m)) (fromJust $ Data.Map.lookup nx m))
                      ns
                  , l
                  )
                ])
            )
            (Data.Map.size m))
    . (&&& (second Data.Set.toList . fromJust . find (\e -> length (snd e) == 4) . Data.Map.toList)) id
    . foldl
        (\m (n, ns) ->
            foldl
                (\m2 n2 ->
                    Data.Map.alter (maybe (Just (Data.Set.fromList [n])) (Just . Data.Set.insert n)) n2
                    $ Data.Map.alter (maybe (Just (Data.Set.fromList [n2])) (Just . Data.Set.insert n2)) n m2)
                m
                ns)
        Data.Map.empty
    . map (second (map (read :: String -> Int)))
    . map (first (read :: String -> Int))
    . map
        (fix
            (\rec (x:xs) ->
            if x == '"'-'"'
            then
                ( []
                , (fix
                    (\rec2 (y:ys) ->
                        if null ys
                        then [[y]]
                        else
                            (\(z:zs) ->
                                if y == '"','"'
                                then []:z:zs
                                else (y:z):zs)
                                (rec2 ys)))
                    xs
                )
            else first (x:) (rec xs)))
    . lines'
```

ran in **10.63s** with **rhci 1.3.0**

b)

```haskell
cat day06.txt | rhci -i -c '(\((x1, y1), (x2026, y2026)) -> (x2026 + 47 - x1, y2026 + 30 - y1))
    . (\((x1, y1), (x2, y2), (x2026, y2026)) -> if y2 - y1 == 29 then ((x1, y1), (x2026, y2026)) else ((x1, -y1), (x2026, -y2026)))
    . (\ps@((x1, y1), (x2, y2), (x2026, y2026)) -> if x2 - x1 == -18 then ps else ((-x1, y1), (-x2, y2), (-x2026, y2026)))
    . (\ps@((x1, y1), (x2, y2), (x2026, y2026)) -> if abs (x2 - x1) == 18 then ps else ((y1, x1), (y2, x2), (y2026, x2026)))
    . (\(m, l, g, g2) -> (\xm -> (\tc -> (tc $ (+xm) $ fromJust $ Data.Map.lookup 1 g, tc $ (+xm) $ fromJust $ Data.Map.lookup 2 g, tc $ (+xm) $ fromJust $ Data.Map.lookup 2026 g)) (\p -> (p `mod` l, p `div` l))) ((\xm -> if xm > 0 then 0 else abs xm) $ minimum $ map snd $ Data.Map.toList g))
    . (\(m, l, g, g2) ->
        (fix
            (\cur (x:xs) g g2 ->
                (\(g21, g22, ys) ->
                    if Data.Map.size g21 == l
                    then (m, l, g21, g22)
                    else cur ys g21 g22)
                   ((\mns ->
                       maybe
                           (g, g2, xs ++ [x])
                           (\ns ->
                               if length ns < 2
                               then (g, g2, xs ++ [x])
                               else 
                                   if length ns == 4
                                   then (g, g2, xs)
                                   else ((\(g21, g22) -> (g21, g22, xs)) $ foldl (
                                       \(g21, g22) n ->
                                           (\fn ->
                                               (\(en, posx) ->
    					       (\dist ->
                                                       if abs dist == 1
    					           then
    					               (if isNothing (Data.Map.lookup (posx + l) g2)
    					               then (Data.Map.insert en (posx + l + dist) $ Data.Map.insert n (posx + l) g21, Data.Map.insert (posx + l + dist) en $ Data.Map.insert (posx + l) n g22)
    					               else (Data.Map.insert en (posx - l + dist) $ Data.Map.insert n (posx - l) g21, Data.Map.insert (posx - l + dist) en $ Data.Map.insert (posx - l) n g22))
    					           else
    					               (if isNothing (Data.Map.lookup (posx + 1) g2)
    					               then (Data.Map.insert en (posx + 1 + dist) $ Data.Map.insert n (posx + 1) g21, Data.Map.insert (posx + 1 + dist) en $ Data.Map.insert (posx + 1) n g22)
    					               else (Data.Map.insert en (posx - 1 + dist) $ Data.Map.insert n (posx - 1) g21, Data.Map.insert (posx - 1 + dist) en $ Data.Map.insert (posx - 1) n g22)))
    					           ((fromJust $ Data.Map.lookup fn g) - posx))
    					       (head $ Data.Set.toList (Data.Set.difference (Data.Set.intersection (fromJust $ Data.Map.lookup n m) (fromJust $ Data.Map.lookup fn m)) (Data.Set.singleton x)), fromJust $ Data.Map.lookup x g))
                                               (fromJust $ find (\nx -> any (\ny -> ny /= x && any (\nz -> nz == n) (fromJust $ Data.Map.lookup ny m)) (fromJust $ Data.Map.lookup nx m)) ns)) (g, g2) (Data.Set.toList $ Data.Set.difference (fromJust $ Data.Map.lookup x m) (Data.Set.fromList ns))))
                           mns)
                       ((Data.Map.lookup x g) >>= (\pos -> pure $ catMaybes $ map (\pos2 -> Data.Map.lookup pos2 g2) [pos + 1, pos - 1, pos + l, pos - l])))))
            (Data.Map.keys m)
            g
            g2)
    . (\(m, (p, (n1:ns))) ->
        (\l ->
            (\g ->
                ( m
                , l
                , g
                , Data.Map.fromList $ map (\(a, b) -> (b,a)) $ Data.Map.toList g
                ))
            
            (Data.Map.fromList
                [ (p, 0)
                , (n1, 1)
                , ( fromJust $ find
                      (\nx -> any (\ny -> ny /= p && any (\nz -> nz == n1) (fromJust $ Data.Map.lookup ny m)) (fromJust $ Data.Map.lookup nx m))
                      ns
                  , l
                  )
                ])
            )
            (Data.Map.size m))
    . (&&& (second Data.Set.toList . fromJust . find (\e -> length (snd e) == 4) . Data.Map.toList)) id
    . foldl
        (\m (n, ns) ->
            foldl
                (\m2 n2 ->
                    Data.Map.alter (maybe (Just (Data.Set.fromList [n])) (Just . Data.Set.insert n)) n2
                    $ Data.Map.alter (maybe (Just (Data.Set.fromList [n2])) (Just . Data.Set.insert n2)) n m2)
                m
                ns)
        Data.Map.empty
    . map (second (map (read :: String -> Int)))
    . map (first (read :: String -> Int))
    . map
        (fix
            (\rec (x:xs) ->
            if x == '"'-'"'
            then
                ( []
                , (fix
                    (\rec2 (y:ys) ->
                        if null ys
                        then [[y]]
                        else
                            (\(z:zs) ->
                                if y == '"','"'
                                then []:z:zs
                                else (y:z):zs)
                                (rec2 ys)))
                    xs
                )
            else first (x:) (rec xs)))
    . lines'
```

ran in **10.66s** with **rhci 1.3.0**
