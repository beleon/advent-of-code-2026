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

ran in **???** with **rhci 1.1.0**: more than 10 minutes -> improved performance in **rhci 1.2.0**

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

## Day 07

Using a single expression was fun enough until now, but I'll be switching to normal Haskell for the following days:

This day got me. First I had a bit of a wrong idea of where this would go which is why I implemented a version with upper and lower bounds which was not necessary at all. Then I got stuck on part b of the day because I approached it as a geometric problem instead of just solving a system of equations. I still finished the day somehow. There's probably still issues left with the code, but I have no desire of cleaning it up. This will have to do.

a)

```haskell
(\(bcs, m) ->
    (fix
        (\rec (bc2:bcs2) m2 ->
        if isJust (fromJust (Data.Map.lookup "SHOVEL" m2)) && isRight (fromJust (fromJust (Data.Map.lookup "SHOVEL" m2)))
        then fromRight undefined (fromJust (fromJust (Data.Map.lookup "SHOVEL" m2)))
        else
            case bc2 of
                    Left (n, u, v) ->
                        (\r ->
                            if isJust r && isRight (fromJust r)
                            then
                                rec bcs2 $ Data.Map.insert n r m2
                            else
                                if isNothing r
                                then rec (bcs2 ++ [bc2]) m2
                                else
                                    rec (bcs2 ++ [bc2]) $ Data.Map.insert n r m2)
                                ((\o1 o2 o3 ->
                                    (if isNothing o1
                                    then Just undefined
                                    else o1)
                                        >>=
                                    (\o11 ->
                                        (if isNothing o2
                                        then Just (o11, undefined)
                                        else fmap (\o22 -> (o11, o22)) o2))
                                        >>=
                                    (\(o11, o22) ->
                                        (if isNothing o3
                                        then Just (o11, o22, undefined)
                                        else fmap (\o33 -> (o11, o22, o33)) o3))
                                        >>=
                                    (\(o11, o22, o33) ->
                                        if (isJust o1) && isRight o11
                                        then o1
                                        else
                                            if (isJust o2 && isRight o22 && isJust o3 && isRight o33)
                                            then
                                               Just $
                                               o22
                                                   >>=
                                               (\(x1,y1) ->
                                                   fmap
                                                       (\(x2, y2) -> ((x1+x2) `div` 2, (y1 + y2) `div` 2))
                                                       o33)
                                            else
                                                if (isJust o2 && isJust o3)
                                                then 
                                                    Just $
                                                    (\((x11, x12),(y11, y12)) ((x21,x22),(y21,y22)) -> 
                                                        if isNothing o1
                                                        then Left (((x11 + x21) `div` 2, (x12 + x22) `div` 2),((y11 + y21) `div` 2, (y12 + y22) `div` 2))
                                                        else
                                                            (\((ox1, ox2), (oy1, oy2)) ->
                                                                Left ((max ox1 ((x11 + x21) `div` 2), min ox2 ((x12 + x22) `div` 2)),(max oy1 ((y11 + y21) `div` 2), min oy2 ((y12 + y22) `div` 2)))
                                                          ) (fromLeft undefined o11)
                                                        )
                                                        (fromLeft undefined (o22 >>= (\(x,y) -> Left ((x,x),(y,y)))
                                                        ))
                                                        (fromLeft undefined (o33 >>= (\(x,y) -> Left ((x,x),(y,y)))
                                                        ))
                                                else
                                                    o1))
                                        (fromJust $ Data.Map.lookup n m2)
                                        (fromJust $ Data.Map.lookup u m2)
                                        (fromJust $ Data.Map.lookup v m2))
                    Right (n, m, (dx, dy)) ->
                        (\r ->
                            if isJust r && isRight (fromJust r)
                            then
                                rec bcs2 $ Data.Map.insert n r m2
                            else
                                if isNothing r
                                then rec (bcs2 ++ [bc2]) m2
                                else
                                    rec (bcs2 ++ [bc2]) $ Data.Map.insert n r m2)
                                ((\o1 o2 ->
                                    (if isNothing o1
                                    then Just undefined
                                    else o1)
                                        >>=
                                            (\o11 ->
                                                if (isJust o1) && isRight o11
                                                then o1
                                                else
                                                    fmap
                                                        (\o22 ->
                                                            if (isLeft o22)
                                                            then
                                                                (\((ox1, ox2),(oy1,oy2)) ((x1, x2), (y1, y2)) ->
                                                                    if isNothing o1
                                                                    then
                                                                        Left ((x1+dx,x2+dx), (y1+dy, y2+dy))
                                                                    else
                                                                        Left       ((max ox1 (x1+dx), min ox2 (x2+dx)),(max oy1 (y1+dy), min oy2 (y2+dy))))
                                                                    (maybe undefined (fromLeft undefined) o1)
                                                                    (fromLeft undefined o22)
                                                            else
                                                                (\(x, y) ->
                                                                    Right (x + dx, y + dy))
                                                                    (fromRight undefined o22))
                                                            o2))
                                        (fromJust $ Data.Map.lookup n m2)
                                        (fromJust $ Data.Map.lookup m m2))))
        bcs
        m)
. (\(as, bs, cs, ds) -> ((map Left bs) ++ (map Right cs), foldl (\m (k, v) -> Data.Map.alter (const (Just $ Just $ Right v)) k m) (Data.Map.fromList $ map ((&&& (const Nothing)) id) $ Data.Set.toList ds) as))
. (\sp -> foldl
    (\(d1, d2, d3, d4) (x1:x2:x3:x4:xs) ->
        case x3 of
        "at" -> ((x1, sp x4):d1, d2, d3, Data.Set.insert x1 d4)
        "between" -> (d1, (x1, x4, head $ drop 1 xs):d2, d3, Data.Set.union d4 (Data.Set.fromList [x1, x4, head $ drop 1 xs]))
        _ -> (d1, d2, (x1, head xs, sp x3):d3, Data.Set.union d4 (Data.Set.fromList [x1, head xs])))
    ([], [], [], Data.Set.empty))
    ((\[x,y] -> (read x :: Int, read y :: Int)) . fix (\rec (x:xs) -> if null xs then [[x]] else if x == ',' then []:(rec xs) else (\(y:ys) -> (if x == '+' then y else x:y):ys) (rec xs)))
. (\f ls -> map f ls)
    (fix
        (\rec (x:xs) ->
        if null xs
        then [[x]]
        else
            if x == ' '
        then []:(rec xs)
        else (\(y:ys) -> (x:y):ys) (rec xs)))
. lines
```

ran in **4.09s** with **rhci 1.3.0**

b)

```haskell
(\(bcs, m) ->
    (fix
        (\rec prbcs2 prm2 rbcs bcs2 m2 ->
        if isJust (fromJust (Data.Map.lookup "X" m2))
        then fromJust (fromJust (Data.Map.lookup "X" m2))
        else
          if null bcs2
          then
            if prbcs2 == reverse rbcs && prm2 == m2
            then error "No progress..."
            else rec rbcs m2 [] rbcs m2
          else
            case (head bcs2) of
                    Right (n, u, v) ->
                        (\r ->
                            if isJust r
                            then
                                rec prbcs2 prm2 rbcs (tail bcs2) $ Data.Map.insert v r m2
                            else
                                rec prbcs2 prm2 ((head bcs2):rbcs) (tail bcs2) m2)
                                ((\o1 o2 o3 ->
                                  if isJust o1 && isJust o2
                                  then
                                      o2 >>=
                                      (\(x1,y1) ->
                                          fmap
                                              (\(x2,y2) ->
                                                  (x1 + (x2 - x1) * 2, y1 + (y2 - y1) * 2))
                                          o1)
                                  else
                                      o3
                                  )
                                        (fromJust $ Data.Map.lookup n m2)
                                        (fromJust $ Data.Map.lookup u m2)
                                        (fromJust $ Data.Map.lookup v m2))
                    Left (Left (n, u, v)) ->
                        (\r ->
                            if isJust r
                            then
                                rec prbcs2 prm2 rbcs (tail bcs2) $ Data.Map.insert n r m2
                            else
                                rec prbcs2 prm2 ((head bcs2):rbcs) (tail bcs2) m2)
                                ((\o1 o2 o3 ->
                                  if isJust o2 && isJust o3
                                  then
                                      o2 >>=
                                      (\(x1,y1) ->
                                          fmap
                                              (\(x2,y2) ->
                                                  ((x2 + x1) / 2, (y2 + y1) /2))
                                          o3)
                                  else
                                      o1
                                  )
                                        (fromJust $ Data.Map.lookup n m2)
                                        (fromJust $ Data.Map.lookup u m2)
                                        (fromJust $ Data.Map.lookup v m2))
                    Left (Right (n, m, (dx, dy))) ->
                        (\r ->
                            if isJust r
                            then
                                rec prbcs2 prm2 rbcs (tail bcs2) $ Data.Map.insert n r m2
                            else
                                rec prbcs2 prm2 ((head bcs2):rbcs) (tail bcs2) m2)
                                ((\o1 o2 ->
                                  if isJust o2
                                  then
                                      fmap
                                          (\(x,y) ->
                                              (x  + dx, y + dy))
                                          o2
                                  else
                                      o1
                                  )
                                        (fromJust $ Data.Map.lookup n m2)
                                        (fromJust $ Data.Map.lookup m m2))))
        []
        Data.Map.empty
        []
        bcs
        m)
    . (\(bcs, m) ->
        (concat $ map (\bc -> either (\(n,u,v) -> [Left (Left (n, u, v)), Right (n, u, v), Right (n, v, u)]) (\(n, m, (dx, dy)) -> [Left (Right (n, m, (dx, dy))), Left (Right (m, n, (-dx, -dy)))]) bc) bcs, m))
    . (\(bcs, m) -> (\bcs2 -> (bcs2, m))
      ((fix 
          (\rec prrbcs pns rrbcs rbcs bcs2 ns ->
              if null rbcs
              then
                  if prrbcs == reverse rrbcs && pns == ns
                  then
                      bcs2
                  else
                      rec rrbcs ns [] rrbcs bcs2 ns
              else
                  (\(l:ls) ->
                      case l of
                          Left (n, u, v) ->
                              if Data.Set.member n ns || Data.Set.member u ns || Data.Set.member v ns
                              then
                                  rec prrbcs pns rrbcs ls (l:bcs2) (Data.Set.union ns (Data.Set.fromList [n, u, v]))
                              else
                                  rec prrbcs pns (l:rrbcs) ls bcs2 ns
                          Right (n, m, _) ->
                              if Data.Set.member n ns || Data.Set.member m ns
                              then
                                  rec prrbcs pns rrbcs ls (l:bcs2) (Data.Set.union ns (Data.Set.fromList [n, m]))
                              else
                                  rec prrbcs pns (l:rrbcs) ls bcs2 ns
                          )
                      rbcs))
          []
          Data.Set.empty
          []
          bcs
          []
          (Data.Set.singleton "X")))
    . ((\(as, bs, cs, ds) -> ((map Left bs) ++ (map Right cs), foldl (\m (k, v) -> Data.Map.alter (const (Just $ Just v)) k m) (Data.Map.fromList $ map ((&&& (const Nothing)) id) $ Data.Set.toList ds) as)))
    . (\(as, bs, cs, ds) ->
        (fix
            (\rec (as, bs, cs, ds) ->
                (\ncs ->
                    (as, bs, Data.Set.toList $ Data.Set.fromList (cs ++ ncs), ds))
                    (foldl
                        (\l ((x,y), s) -> l ++ concat [ if ((Data.Set.member (u1, u2) s) || (Data.Set.member (v1, v2) s)) then [(n1, n2, (x, y)), (u1, u2, (x, y)), (v1, v2, (x, y))] else [(n1, n2, (x, y)), (u1, v2, (x, y)), (v1, u2, (x, y))] | (n1, u1, v1) <- bs, (n2, u2, v2) <- bs, (n1, u1, v1) /= (n2, u2, v2), (Data.Set.member (n1, n2) s && Data.Set.member (u1, u2) s) || (Data.Set.member (n1, n2) s && Data.Set.member (v1, v2) s) || (Data.Set.member (n1, n2) s && Data.Set.member (u1, v2) s) || (Data.Set.member (n1, n2) s && Data.Set.member (v1, u2) s) || (Data.Set.member (u1, u2) s && Data.Set.member (v1, v2) s) || (Data.Set.member (u1, v2) s && Data.Set.member (v1, u2) s) ])
                        [] $ Data.Map.toList
                            (foldl (\mm (n, m, (x, y)) ->
                                Data.Map.alter
                                    (\s -> Just $ Data.Set.insert (m, n) (maybe Data.Set.empty id s))
                                    (-x, -y)
                                $ Data.Map.alter
                                    (\s -> Just $ Data.Set.insert (n, m) (maybe Data.Set.empty id s))
                                    (x, y)
                                    mm)
                            Data.Map.empty cs))))
        (as, bs, cs, ds))
    . (\(as, bs, cs, ds) -> (fix (\rec (as, bs, cs, ds) -> (\(as2, bs2, cs2, ds2) -> (\(as3, bss3, css3, ds3) -> if Data.Set.fromList bs2 == bss3 && Data.Set.fromList cs2 == css3 then (as3, Data.Set.toList bss3, Data.Set.toList css3, ds3) else rec (as3, Data.Set.toList bss3, Data.Set.toList css3, ds3)) (as2, Data.Set.fromList bs2, Data.Set.fromList cs2, ds2)) (
       ((\(as, bs, cs, ds) ->
           (\eqs -> (as, bs, cs ++ eqs, ds))
               (concat (map (\(n1, u1, v1) -> concat $ map (\(n2, u2, v2) -> (if (u1 == u2 && v1 == v2 || u1 == v2 && u2 == v1) then [(n1, n2, (0, 0)), (n2, n1, (0, 0))] else []) ++ (if ((n1 == n2 && u1 == u2)) then [(v1, v2, (0, 0)), (v2, v1, (0, 0))] else []) ++ (if ((n1 == n2 && u1 == v2)) then [(u2, v1, (0, 0)), (v1, u2, (0, 0))] else []) ++ (if ((n1 == n2 && v1 == u2)) then [(u1, v2, (0, 0)), (v2, u1, (0, 0))] else []) ++ (if ((n1 == n2 && v1 == v2)) then [(u1, u2, (0, 0)), (u2, u1, (0, 0))] else [])) bs) bs)))
        . (\(as, bs, cs, ds) ->
            (\eqs -> (as, bs ++ eqs, cs, ds))
                (concat (map (\(n1, m1, (dx, dy)) ->
                    if (dx == 0 && dy == 0)
                    then 
                        concat $ map (\(n2, u2, v2) ->
                           if n1 == n2
                           then [(m1, u2, v2), (m1, v2, u2)]
                           else 
                               if m1 == n2
                               then [(n1, u2, v2), (n1, v2, u2)]
                               else [])
                           bs
                    else
                      []
                    ) cs)))
                 ) (as, bs, cs, ds)))) (as, bs, cs, ds))
    . (\sp -> foldl
        (\(d1, d2, d3, d4) (x1:x2:x3:x4:xs) ->
            case x3 of
            "at" -> ((x1, sp x4):d1, d2, d3, Data.Set.insert x1 d4)
            "between" -> (d1, (x1, x4, head $ drop 1 xs):d2, d3, Data.Set.union d4 (Data.Set.fromList [x1, x4, head $ drop 1 xs]))
            _ -> (d1, d2, (x1, head xs, sp x3):d3, Data.Set.union d4 (Data.Set.fromList [x1, head xs])))
        ([], [], [], Data.Set.empty))
        ((\[x,y] -> (fromIntegral (read x :: Int) :: Rational, fromIntegral (read y :: Int) :: Rational)) . fix (\rec (x:xs) -> if null xs then [[x]] else if x == ',' then []:(rec xs) else (\(y:ys) -> (if x == '+' then y else x:y):ys) (rec xs)))
    . (\f ls -> map f ls)
        (fix
            (\rec (x:xs) ->
            if null xs
            then [[x]]
            else
                if x == ' '
            then []:(rec xs)
            else (\(y:ys) -> (x:y):ys) (rec xs)))
    . lines
```

ran in **???** with **rhci 1.3.0**: more than 10 minutes

No improvement to rhci is needed here, this is on me (the performance of my solution is too bad), not rhci. I used ghc to get the result. The ghc compiled binary finished in 25.20s.

## Day 08

a)

```haskell
fullSequence' :: String -> Int -> String
fullSequence' seed step = x:fullSequence' xs (step + 1)
    where
        appendix = reverse $ take step seed
        (x:xs) = seed ++ appendix

fullSequence :: String -> String
fullSequence = (flip fullSequence') 1

parseInput :: String -> (String, Int, Int)
parseInput = (\[seedLine, pStartLine, pLengthLine] -> (drop 6 seedLine, read $ drop 16 pStartLine, read $ drop 17 pLengthLine)) . take 3 . lines

main :: IO ()
main = interact ((\(seed, start, length) -> take length $ drop (start - 1) $ fullSequence seed) . parseInput)
```

ran in **756.46ms** with **rhci 1.3.0**

b)

```haskell
sizes :: Int -> Int -> [Int]
sizes size0 sizeNeeded = reverse $ take (length (takeWhile (< sizeNeeded) fullSizes) + 1) fullSizes
    where
        fullSizes = [size0] ++ zipWith (+) fullSizes [1..]

baseOffset :: Int -> [Int] -> Int -> Int
baseOffset _ [] offset = offset
baseOffset index (x:xs) offset = baseOffset (index - 1) xs previousOffset 
    where
        previousOffset = if (x < offset) then index + index + x - offset else offset

findPassword :: (String, Int, Int) -> String
findPassword (seed, offset, pwLength) = map ((seed !!) . (flip (-) 1) . baseOffset (length sizesI) sizesI) offsets
    where
        sizesI = sizes (length seed) (offset + pwLength - 1)
        offsets = take pwLength $ map (+ offset) [0..]

parseInput :: String -> (String, Int, Int)
parseInput = (\[seedLine, pStartLine, pLengthLine] -> (drop 6 seedLine, (+ 100000000000000) $ read $ drop 16 pStartLine, read $ drop 17 pLengthLine)) . take 3 . lines

main :: IO ()
main = interact (findPassword . parseInput)
```

ran in **???** with **rhci 1.3.0**: more than 10 minutes

No improvement to rhci needed here. My solution is suboptimal and the crunch that my solution uses is expected to perform badly on rhci, so there's nothing to do here (except maybe implement a better solution). Ghc compiled binary runs in 163.10s
