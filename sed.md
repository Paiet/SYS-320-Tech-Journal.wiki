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