## Check the moves

## Step 1

Clear `player_moves`{:class="block3variables"} and `buddy_moves`{:class="block3variables"} when a new game starts.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [start v]
set [moves allowed v] to (0)
switch costume to (normal v)
+delete all of [player_moves v]
+delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```

## Step 2

Wait until both lists are the same length. Then set `moves allowed`{:class="block3variables"} to `0`{:class="block3variables"}.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [moves allowed v] to (1)
start sound (you try v)
say [You try] for (1) seconds
+wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
+set [moves allowed v] to (0)
```

## Step 3

Did the player copy the moves in order? Use `if <> then else`{:class="block3control"} to compare the moves in both lists.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [moves allowed v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [moves allowed v] to (0)
+if <(buddy_moves :: list) = (player_moves :: list)> then
else
end
```

## Step 4

If the lists match, make **Code Buddy** say “Well done” and start the next turn.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [moves allowed v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [moves allowed v] to (0)
if <(buddy_moves :: list) = (player_moves :: list)> then
+start sound (well done v)
+say [Well done] for (1) seconds
+broadcast (buddy turn v)
else
end
```

## Now run your code

Click the green flag. **Code Buddy** should start with one move.

After “You try”, copy the move. **Code Buddy** should say “Well done”, repeat the first move and add one more.

If you make a mistake, the game stops for now.

![Code Buddy says "Well done" after the player copies the wave, then performs wave and dance.](images/step_10.gif){:width="450px"}
