## Copy the button script

## Step 1

![wave](images/wave-sprite.png){:width="100px"}

Drag the `when this sprite clicked`{:class="block3events"} script from **wave** onto **jump** in the Sprite pane. Let go when **jump** lights up.

![The pointer drags the whole script by its top block and drops it onto the jump sprite.](images/copy-wave-script.gif){:width="450px"}

Copy the same script from **wave** to **blink** and **dance**.

## Step 2

In each copy, change `wave`{:class="block3variables"} in the `add`{:class="block3variables"} block to the name of the button.

![jump](images/jump-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
if <(moves allowed) = (1)> then
if <(length of [player_moves v]) < (length of [buddy_moves v])> then
add [jump] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
end
```

![blink](images/blink-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
if <(moves allowed) = (1)> then
if <(length of [player_moves v]) < (length of [buddy_moves v])> then
add [blink] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
end
```

![dance](images/dance-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
if <(moves allowed) = (1)> then
if <(length of [player_moves v]) < (length of [buddy_moves v])> then
add [dance] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
end
end
```

## Now run your code

Click the green flag. When **Code Buddy** says "You try", click the **jump**, **blink** and **dance** buttons. Each one pops, until you've made as many moves as **Code Buddy**.

![Each button grows and shrinks when it's clicked.](images/step_9.gif){:width="450px"}
