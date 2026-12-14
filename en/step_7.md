## Make the wave button pop

Record the player's move and make the **wave** button pop when the player clicks it.

Add `when this sprite clicked`{:class="block3events"}, then `set size to () %`{:class="block3looks"}, `add [] to [player_moves]`{:class="block3variables"}, `change size by ()`{:class="block3looks"}, `play sound () until done`{:class="block3sound"} and `change size by ()`{:class="block3looks"}. Type `wave`{:class="block3variables"} in the `add`{:class="block3variables"} block and `-10`{:class="block3looks"} in the second `change size by ()`{:class="block3looks"}.

![wave](images/wave-sprite.png){:width="100px"}

```blocks3
when this sprite clicked
set size to (100) %
add [wave] to [player_moves v]
change size by (10)
play sound (Pop v) until done
change size by (-10)
```

## Now run your code

Click the **wave** button. It grows, plays the `Pop`{:class="block3sound"} sound and shrinks back.

![The wave button grows and shrinks when it's clicked.](images/step_7.gif){:width="450px"}
