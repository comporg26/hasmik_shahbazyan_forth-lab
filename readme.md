look at this: https://gforth.org/manual/1.0/Tutorial.html
and at this introduction to forth: https://github.com/comporg26/BBS/tree/main/forth



read lab.fs, edit it, and run with

```
gforth lab.fs
```

before running all, you can experiment in gforth shell.
just type gforth and test your solutions there.

correct output should be apprx like:

```
-- Running Tests --
1) hello ->
Hello, World!
2) double 5 ->
10
3) sum2 (4 + 7) ->
11
4) squared 5 ->
25
5) cubed 3 ->
27
6) is-less? ->
YES
NO
NO
7) my-negate ->
-5
3
squaresum tests:
12
30
2
6

square-of-sum tests:
4
25
25
49
```

have fun!
