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

Note: ded must be {f1f2, f1*c1*c2}, because neg goals and impl with freq=0 shouldn't lead to strong goal<br/>

## structural deducation (forward/backward)
> (&/, a, b)!<br/>
> |- structural ded, desire ded<br/>
> a! <br/>

is used to derive goals
## revision
