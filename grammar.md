```
uis -> cmds elements
 
cmd -> @id string
cmds -> cmds cmd | empty
 
elements -> elements element
element -> customEs | funcEs | aniEs
 
customEs -> customEs customElement | empty
funcEs -> funcEs funcElement | empty
aniEs -> aniEs aniElement | empty
 
index -> number
indexs -> indexs, index | empty
 
customElement -> _id \n props | _id-lists \n props
funcElement -> id \n props | id-lists \n props
aniElement -> :id \n aniCollects
lists -> [indexs]
 
prop -> tab id = value
props -> props prop | empty
 
 
aniProp -> aniName=value
aniProps -> aniProps,aniProp
aniCollects -> \n name=aniName \t \n aniCollects \n tab aniProps 
 
animationRepeat -> number | r number | number, number | number, r number
animationTime -> number | number, number | number, +number
value -> term | string | vector | hexcolor | filename | framefile | motion
 
vector -> term, term | (term, term)
term -> expr - expr | expr + expr | expr
expr -> number | px | percent
 
motion -> !aniProps
percent -> number%
px -> number px
 
filename -> string
framefile -> string / number - number
```