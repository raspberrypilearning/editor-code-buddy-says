## Make the wave button pop

## Step 1

When the **wave** button is clicked, set its size to `100%`{:class="block3looks"} and add `wave`{:class="block3variables"} to `player_moves`{:class="block3variables"}.

![wave](images/wave-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
set size to (100) %
add [wave] to [player_moves v]
```

## Step 2

Make the button grow, play the `Pop`{:class="block3sound"} sound and shrink back.

```blocks3
when this sprite clicked
set size to (100) %
add [wave] to [player_moves v]
+change size by (10)
+play sound (Pop v) until done
+change size by (-10)
```

## Now run your code

Click the **wave** button. It grows, plays the `Pop`{:class="block3sound"} sound and shrinks back.

![The wave button grows and shrinks when it's clicked.](images/step_7.gif){:width="450px"}
