-   Structured Commands

    -   if statements

        -   `if_statements.txt`
        -   `if` and `else` curly braces are separate from the gawk start/stop braces
            -   Make sure each has their own set of curly braces accounted for
        -   EXAMPLE: `gawk '{if ($1 > $2) print $1,$2}' file2.txt` (single line if)
        -   EXAMPLE: `gawk -f gawk_if.gawk file2.txt` (alternate if format)
        -   EXAMPLE: `gawk -f gawk_if_multi.gawk file2.txt` (multi-command if)
        -   EXAMPLE: `gawk -f gawk_if_else.gawk file2.txt` (if-else statement)
    -   while statements

        -   `while_statements.txt`
            -   EXAMPLE: `gawk -f gawk_while.gawk file3.txt` (simple while loop)
        -   Using a `break` statement
            -   EXAMPLE: `gawk -f gawk_break.gawk file3.txt` (shows a break)
        -   Using a `continue` statement
            -   EXAMPLE: `gawk -f gawk_continue.gawk file3.txt` (should skip iteration 5)
    -   do-while statements

        -   `do_while.txt`
            -   Doesn't check `while` condition until statements above it are executed
            -   Great for running your condition at least once before checking whether `while` is TRUE or FALSE
            -   EXAMPLE: `gawk -f gawk_dowhile.gawk`
                -   Notice that the script counts to 11, even though the `while` condition stipulates `while (i <= 10)`
                    -   `i` is incremented before the `while` condition is evaluated, resulting in the printing of 11
                -   Here is another way to see it
                    -   `i` value begins set to 11
                        -   EXAMPLE: `gawk -f gawk_dowhile2.gawk`
                            -   Again the script prints 11, because it has yet to evaluate the `while` condition
    -   for statements

        -   C-style for loop
        -   EXAMPLE: `for_Cstyle.txt`
        -   EXAMPLE: `gawk -f gawk_for_Cstyle.gawk`
            -   simple for loop that counts to 5