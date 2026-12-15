## Keep score

## Step 1

Make a variable called `score`{:class="block3variables"}. Choose **For all sprites**.

Set `score`{:class="block3variables"} to `0`{:class="block3variables"} at the start of each game.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [start v]
set [accepting moves v] to (0)
switch costume to (normal v)
delete all of [player_moves v]
delete all of [buddy_moves v]
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
+set [score v] to (0)
broadcast (buddy turn v)
```

## Step 2

Give the player one point for each correct sequence.

In the `else`{:class="block3control"} section, use `join`{:class="block3operators"} to show the final `score`{:class="block3variables"}. Leave a space after `Your score was`{:class="block3operators"}.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
set [accepting moves v] to (1)
start sound (you try v)
say [You try] for (1) seconds
wait until <(length of [buddy_moves v]) = (length of [player_moves v])>
set [accepting moves v] to (0)
if <(buddy_moves :: list) = (player_moves :: list)> then
+change [score v] by (1)
start sound (well done v)
say [Well done] for (1) seconds
broadcast (buddy turn v)
else
start sound (uh oh v)
say [You went wrong. Try again] for (2) seconds
+say (join [Your score was ] (score)) for (5) seconds
broadcast (start v)
end
```

## Now run your code

Click the green flag. Copy some moves correctly, then make a mistake. After "You went wrong. Try again", **Code Buddy** tells you your score.

![The player copies one turn, then goes wrong. Code Buddy says "Your score was 1".](images/step_12.gif){:width="450px"}
