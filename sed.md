sed
---

-   Stream Editor (`sed`)
    -   Able to edit text in files without opening
    -   It doesn't modify the data in the file
    -   Running sed
        -   `echo "This is a good sentence" | sed 's/sentence/paragraph/'`
        -   `sed 's/sentence/paragraph/ sedFile.txt'`
    -   Multiple commands
        -   To issue more than one command use `-e` option
        -   `sed -e 's/good/bad/; s/sentence/paragraph/' sedFile.txt`
        -   Can also use secondary prompt for ease of use

            ```
            sed -e '
            > s/good/bad/
            > s/sentence/paragraph/' sedFile.txt

            ```

    -   `sed` Script Files
        -   Use the `-f` option to employ sed script files
        -   `sed -f sedScript.sed sedFile.txt`
    -   More `sed` Commands
        -   Substitution Flags
            -   EXAMPLE: `sed_flags.txt` SHOW THIS FIRST! DESCRIPTIONS ARE HERE
            -   # EXAMPLE: `sed 's/w/v/2' ttls.txt`
            -   g EXAMPLE: `sed 's/w/v/g' ttls.txt`
            -   p EXAMPLE: `sed -n 's/first/beginning/; s/another/a boring/p' sedFile2.txt`
            -   w EXAMPLE: `sed 's/first/beginning/w testOut.txt' sedFile2.txt`
    -   Readability
        -   `sed` character substitution
            -   Some chars make reading the command difficult and confusing
                -   Like the forward slash /
                -   It is used in places like file paths
                -   What if I want to edit a string that contains file paths?
                -   EXAMPLE: `sed 's/\/bin\/bash/\/bin\/zsh/' /etc/passwd`
                -   vs.
                -   EXAMPLE: `sed 's!/bin/bash!/bin/zsh!' /etc/passwd` (!!!!!)
                -   EXAMPLE: `sed 's,/bin/bash,/bin/zsh,' /etc/passwd` (commas)
Intro to sed Pt.2
-----------------

-   `sed` Addresses
    -   Allows you to...
        -   Reference a numeric line or range of lines
        -   Single Line Reference
            -   EXAMPLE: `sed '2s/what/who/' ttls.txt`
        -   Line Range Reference
            -   EXAMPLE: `sed '2,3s/w/v/' ttls.txt`
        -   Start substitution at specific line #, then continue through all lines after
            -   EXAMPLE: `sed '2,$s/w/v/' ttls.txt`
        -   Using a string pattern as a line reference
            -   EXAMPLE: `sed '/world/s/the/this/' ttls.txt`
                -   Notice that only the line with the word "world" switched "the" for "this"
-   Grouping Commands with {}
    -   Grouping is used to pass multiple commands to single lines
    -   ```
        $ sed '2{
          > s/wonder/ponder/
          > s/what/who/
          > }' ttls.txt

        ```

-   Delete lines
    -   `sed 'd' ttls.txt` (Deletes all lines)
    -   `sed '4d' ttls.txt` (Delete line 4)
    -   `sed '3,4d' ttls.txt` (Delete range of lines)
    -   `sed '4,$d' ttls.txt` (Delete from line 4 to end of file)
    -   `sed '/world/d' ttls.txt` (Delete line with matching string pattern)