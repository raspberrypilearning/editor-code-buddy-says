## Wait for your turn

Make the **wave** button work only during the player's turn, and only until the player has made as many moves as **Code Buddy**.

## Step 1

Add `set [accepting moves] to ()`{:class="block3variables"} under `when I receive [start]`{:class="block3events"} and type `0`{:class="block3variables"}. Add another `set [accepting moves] to ()`{:class="block3variables"} under `delete all of [player_moves]`{:class="block3variables"} and type `1`{:class="block3variables"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [start v]
+set [accepting moves v] to (0)
switch costume to (normal v)
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
+set [accepting moves v] to (1)
start sound (you try v)
say [You try] for (1) seconds
```

## Step 2

Add `if <> then`{:class="block3control"} around the blocks under `set size to () %`{:class="block3looks"}, then another `if <> then`{:class="block3control"} inside it, around the same blocks.

In the first `if`{:class="block3control"}, put `() = ()`{:class="block3operators"} with `accepting moves`{:class="block3variables"} and `1`{:class="block3operators"}. In the second, put `() < ()`{:class="block3operators"} with `length of [player_moves]`{:class="block3variables"} and `length of [buddy_moves]`{:class="block3variables"}.

![wave](images/wave-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
set size to (100) %
+if <(accepting moves) = (1)> then
if <(length of [player_moves v]) < (length of [buddy_moves v])> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
end
```

## Now run your code

Click the green flag and click the **wave** button while **Code Buddy** is moving. Nothing happens. After **Code Buddy** says "You try", the button pops again.

![Clicking the wave button does nothing while Code Buddy moves, then it pops after "You try".](images/step_8.gif){:width="450px"}
