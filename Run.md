`egor run` will take your main solution and run it against all of the files and display the status (AC|TL|WA)

the default checker used to assess your solution's correctness is the "diff" checker, which basically checks line by line for differences, you can override it with one of the available checkers by using the `--checker={checker-name}`.

At the time of writing this document there are two available checkers `diff` and `tokens`, if you think we need to add others, writing them is not so hard, create an Issue, or better submit a PR :)