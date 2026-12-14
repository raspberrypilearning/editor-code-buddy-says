## Change the pitch

Make **Code Buddy**'s voice higher or deeper.

Add `set [pitch] effect to ()`{:class="block3sound"} above `broadcast (start)`{:class="block3events"} and type `60`{:class="block3sound"}.

![code buddy](images/code-buddy-sprite.png){:width="100px"}

```blocks3
when green flag clicked
+set [pitch v] effect to (60) :: sound
broadcast (start v)
```

## Now run your code

Click the green flag. **Code Buddy**'s voice sounds higher, whether it's your recording or the original voice. Change `60`{:class="block3sound"} to `-60`{:class="block3sound"} to make it deeper.
