# Procedural
## operation deduction (forward)
> (&/,a,op())!<br/>
> event a.<br/>
> |- ded<br/>
> event op()!<br/>

is used for deriving ops for goal driven behaviour
## goal deduction (backward)
> a!<br/>
> (&/, x, y) =/> a.<br/>
> |- ded<br/>
> (&/, x, y)!<br/>
## structural deducation (forward/backward)
> (&/, a, b)!<br/>
> |- structural ded, desire ded<br/>
> a! <br/>

is used to derive goals
## revision
