Functions
---------

-   Functions
    -   Repeated code can be reduced to a function
    -   Libraries of reusable code

    ```
    function_name() {
      code
    }

    ```

    or

    ```
    function function_name {
      code
    }

    ```

    -   Function names must be unique
    -   Functions can't be used before they are defined
        -   This is why you see most functions at the top of scripts
    -   EXAMPLE: `func_basic.sh`
    -   Reusing function names
        -   Works like a variable name
            -   You reassign what the function does if you reuse the name
            -   EXAMPLE: `func_sameName.sh`
    -   Returning a Value
        -   EXAMPLE: `func_return.sh`
        -   `return` command
            -   Follows the *exit status* rules
                -   0-255 UNCOMMENT LINE
                -   Grab *exit status* as soon as function ends...OR ELSE!!!!
                    -   UNCOMMENT LINE
    -   Function output as *exit status*
        -   EXAMPLE: `func_output.sh`
            -   Break script
                -   `sudo chown root:root outputFun2.txt`
                -   Rerun script and see error
    -   Using Variables in Functions
        -   Global
            -   Seen by the entire script
                -   Functions can use them too
                -   Careful using global vars in functions
                    -   The function can change the value of the global var
                    -   EXAMPLE: `func_globalVar.sh`
        -   Local
            -   Uses the `local` keyword
            -   EXAMPLE: `func_localVar.sh`
    -   Creating a Library
        -   File(s) that contain functions
        -   Can be called from the command line
            -   But then only that shell can use them
        -   Can be called by the library(file) name in any script
            -   Gotta use the `source` command
                -   `source ./library_file`
                -   `. ./library_file`
                -   EXAMPLE: `func_sysAdminLib.sh`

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
Intro to sed Pt.3
-----------------

-   Inserting and Appending text
    -   Insert adds line BEFORE specified line
        -   USES BACKSLASH
        -   `sed 'i\Now you know' knowing.txt` (Basic insert)
        -   `sed '4i\!!!!!!!!INSERTED LINE!!!!!!!!!!' ttls.txt`
        -   ```
            $ sed '4i\
            > !!!!!!!!INSERTED LINE!!!!!!!!!!' ttls.txt

            ```

        -   ```
            $ sed '4i\
            > !!!!!!!!INSERTED LINE!!!!!!!!!!\
            > !!!!!!!!SECOND INSERT!!!!!!!!!!' ttls.txt

            ```

    -   Append adds line AFTER specified line
        -   `sed 'a\This is another sentence' sedFile.txt` (Basic Append)
        -   `sed '4a\!!!!!!!!APPENDED LINE!!!!!!!!!!' ttls.txt`
        -   ```
            $ sed '4a\
            > !!!!!!!!APPENDED LINE!!!!!!!!!!' ttls.txt

            ```

        -   ```
            $ sed '4a\
            > !!!!!!!!APPENDED LINE!!!!!!!!!!\
            > !!!!!!!!SECOND APPEND!!!!!!!!!!' ttls.txt

            ```

-   Changing lines
    -   Uses the same format as *insert* and *append*
        -   `sed '4c\This line has been censored!' ttls.txt`
        -   `sed` address patterns and ranges work as well
            -   `'/diamond/c\This line has been censored!' ttls.txt`
            -   `'3,4c\These lines have been censored!' ttls.txt`
-   Transforming Characters
    -   Replace single characters from a set with characters from another set
        -   `sed 'y/abc/xyz/' sed_transform.txt`
    -   Transform applies to ALL iterations on each line
    -   Transform CANNOT be limited to specific iteration(s)
-   Printing Revisited
    -   Print using string addresses
        -   `sed -n '/diamond/p' ttls.txt` (prints line with "diamond" in it)
    -   Print using number address
        -   `sed -n '3,4p' ttls.txt` (prints lines 3 and 4)
    -   Add line numbers to print output with `=`
        -   Helps with finding line numbers of lines with matching pattern
        -   `sed '=' longFile.txt`
        -   `sed -n '/unlocked/{=;p}' longFile.txt`
-   Reading from a separate file
    -   `sed '3r extra.txt' ttls.txt`
Intro to gawk
-------------

-   GAWK
    -   Like sed, but more
    -   Programming language
        -   variables
        -   logical operations
            -   if-then
            -   loops
        -   Format and Generate reports
    -   GAWK format
        -   `gawk '{print "hello world"}'`
            -   No file was given, so gawk reads from STDIN
            -   Type anything and gawk prints "hello world"
            -   Ctrl+d to send EOF
        -   Data fields
            -   Much like positional parameters
            -   $0, $1, $2, $n
                -   $0 represents the entire line of text
                -   $1 represents the first data field in a line of text
                -   $2 represents the second data field in a line of text
                -   $n represents the nth data field in a line of text
            -   Data fields are defined by the field separation character
                -   Default Field Separation character is any whitespace character
                    -   <space>
                    -   <TAB>
        -   Passing commands
            -   Options (gawk_options.txt)
            -   Simple Example
                -   `gawk -F: '{print $3}' inventory.txt`
            -   Multiple commands
                -   Separated by semicolon ;
                -   `echo "This is the best test ever!" | gawk '{$4="greatest"; print $0}'`
            -   GAWK Script files
                -   `gawk_script1.gawk`
                -   `gawk -F: -f gawk_script1.gawk inventory.txt`
                -   `gawk_script2.gawk` (multi-line commands)
                -   `gawk -F: -f gawk_script2.gawk inventory.txt`
                -   BEGIN
                    -   Runs script(s) before processing data
                -   END
                    -   Runs script(s) after processing data
                    -   EXAMPLE: `gawk_script3.gawk`