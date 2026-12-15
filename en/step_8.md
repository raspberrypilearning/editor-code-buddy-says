## Wait for your turn

## Step 1

Make a variable called `moves allowed`{:class="block3variables"}. Choose **For all sprites**.

The buttons use `moves allowed`{:class="block3variables"} to check whose turn it is. This stops clicks from counting while **Code Buddy** shows the moves.

Set `moves allowed`{:class="block3variables"} to `0`{:class="block3variables"} at the start of the game.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when I receive [start v]
+set [moves allowed v] to (0)
switch costume to (normal v)
delete all of [all_moves v]
add [wave] to [all_moves v]
add [jump] to [all_moves v]
add [blink] to [all_moves v]
add [dance] to [all_moves v]
broadcast (buddy turn v)
```

Set it to `1`{:class="block3variables"} when the player’s turn begins.

```blocks3
when I receive [player turn v]
delete all of [player_moves v]
+set [moves allowed v] to (1)
start sound (you try v)
say [You try] for (1) seconds
```

## Step 2

Use `if <> then`{:class="block3control"} so the **wave** button only records a move and pops when `moves allowed`{:class="block3variables"} is `1`{:class="block3operators"}.

![wave](images/wave-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
+if <(moves allowed) = (1)> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
```

## Step 3

Inside the first `if`{:class="block3control"}, add a second `if`{:class="block3control"}. Only accept another move if `player_moves`{:class="block3variables"} is shorter than `buddy_moves`{:class="block3variables"}.

```blocks3
when this sprite clicked
if <(moves allowed) = (1)> then
+if <(length of [player_moves v]) < (length of [buddy_moves v])> then
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
end
```

## Now run your code

Click the green flag. Try **wave** while **Code Buddy** moves. It should stay still.

After “You try”, click **wave** several times. It should pop once for each move in the sequence, then stop.

![Clicking the wave button does nothing while Code Buddy moves, then it pops after "You try".](images/step_8.gif){:width="450px"}
