### First you must create a tier
/r+ newtier <rank/priority> <chance> <name>
  
`/r+ newtier 1 500 spaces do_work 👍 `

_chance represents the odds, 1/500 in this case._

### Then you must create a reward
/r+ newreward <tier id/tier name> <name>

`/r+ newreward 1 yes spaces do work👍`

### Now you must set items to the reward
/r+ setrewards <reward>

`/r+ setrewards yes spaces do work👍`
This will open a GUI, you can drop as many items as you want in this GUI.
