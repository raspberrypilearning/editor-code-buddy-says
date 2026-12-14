## Game over

Start a new game when the player makes a mistake.

## Step 1

Inside the `else`{:class="block3control"}, add `start sound ()`{:class="block3sound"}, `say () for () seconds`{:class="block3looks"} and `broadcast ()`{:class="block3events"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to (0)
if <(buddy_moves :: list) = (player_moves :: list)> then
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
+start sound (uh oh v)
+say [You went wrong. Try again] for (2) seconds
+broadcast (start v)
end
```

## Step 2

Add two `delete all of []`{:class="block3variables"} blocks under `switch costume to ()`{:class="block3looks"}, for `player_moves`{:class="block3variables"} and `buddy_moves`{:class="block3variables"}.

```blocks3
when I receive [start v]
set [accepting moves v] to (0)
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

## Now run your code

Click the green flag. When **Code Buddy** says "You try", click the wrong button. **Code Buddy** plays the `uh oh`{:class="block3sound"} sound and says "You went wrong. Try again", then starts a new game with one move.

![The player clicks blink instead of wave. Code Buddy says "You went wrong. Try again", then starts again with one move.](images/step_11.gif){:width="450px"}
