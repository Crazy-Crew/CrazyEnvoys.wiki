### How to use the chance system in CrazyEnvoys:
If you've opened any of the tier files, you should be able to recognize two settings relating to probability. These will be `Spawn-Chance` and `Chance`.

`Spawn-chance` is the probability that the specific tier/envoy type will spawn in the world, this cannot be turned off, so if you want to **_always_** spawn that specific tier, set it to 100. 

`Chance` is the probability that a prize will be given to the user. It also cannot be turned off, so set `Chance` to 100 for it to be given every time. 

If you have multiple prizes, and do not have the setting `Bulk-Prizes.Toggle` set to `false` and a prize has 100% probability, there is no other chance for another prize to be selected. Set to `true` for this to allow for a guaranteed selection of at least one prize and the chance for however many more. 


### Checking all prizes:
1. Loops through a list of prizes, checking each one individually
2. Checks if the individual prize has a successful probability of being selected.
3. If it is successful then it puts the prize into a winning list. If not, it does nothing.
4. Continues through the loop, repeating steps 2 & 3 until it reaches the end of the list.

### After all prizes have been checked:
1. A random prize is chosen from the list of items from the previous step. (It does not worry about chances the prize has in this state from the crate files)
2. Once the prize is picked it will be given to the player.
