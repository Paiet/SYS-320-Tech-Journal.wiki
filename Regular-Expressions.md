-   What is RegEx?
    -   Pattern matching using special engines and characters
-   RegEx types
    -   Basic Regular Expression (BRE)
    -   Extended Regular Expression (ERE)
-   RegEx patterns
    -   Case sensitive
    -   Text-for-text comparison
        -   `echo "shell scripting is fun" | sed -n '/shell/p'` (WORKS)
        -   `echo "shell scripting is fun" | sed -n '/ell scr/p'` (WORKS)
        -   `echo "Shell scripting is fun" | sed -n '/shell/p'` (FAILS)
-   BRE: RegEx Special Characters
    -   `regex_special_chars.txt`
    -   Escape Character\
    -   Anchors
        -   ^pattern
            -   Match pattern at beginning of line
        -   pattern$
            -   Match pattern at end of line
        -   ^pattern$
            -   Match line that begin and end with specified pattern
                -   `sed -n '/^Authorization: FAILED$/p' file1.txt`
                    -   Looks for lines that only contain the pattern "Authorization: FAILED"
                -   `sed '/^$/d' file1.txt`
                    -   Deletes empty lines
    -   BRE: dot(.) Character
        -   Matches any single character except newline
            -   `sed -n '/.ing/p' file1.txt`
                -   Matches lines with ring, sing, wring, fishing, etc
            -   There must be a character to the left of the dot(.)
                -   Even if it is a whitespace

    -   BRE: Character Classes
        -   A user-defined selection of characters for the purpose of RegEx matching
        -   Characters are bounded by []
            -   EXAMPLE: `sed -n '/l[eiou]ft/p' file1.txt`
            -   EXAMPLE: `sed -i 's/[nN][oO][wW]/presently/g' file1.txt`
            -   EXAMPLE: `sed -n '/[23][0189]/p' file1.txt`
                -   Looking for numbers 28-31
                -   Show the list first
                -   If numbers 20 and 21 were in the list, sed would return as well

Regular Expressions Pt.2
------------------------

-   Character Class Negation
    -   "Blacklisting" the defined Character Class
    -   EXAMPLE: `sed -n '/l[^eu]ft/p' file1.txt`
        -   Show original l[eiou]ft example first so this example has context and contrast
-   Ranges
    -   [0-9]
        -   EXAMPLE: `sed -n '/192.168.[2-4]/p' file2.txt`
            -   Grabs IPs with 2,3,4 in the 2nd octet
    -   [a-z]
        -   EXAMPLE: `sed -n '/[a-z]$/p' file2.txt`
            -   Grabs lines with any lowercase letter at the end
            -   Lines with words like "TEST" should be omitted from results
    -   [A-Z]
        -   EXAMPLE: `sed -n '/[A-Z]$/p' file2.txt`
            -   Grabs lines with any uppercase letter at the end
            -   Lines with words like "Test" should be omitted from results
    -   [a-zA-Z]
        -   EXAMPLE: `sed -n '/[a-zA-Z]$/p' file2.txt`
            -   Looks for lines that end with any letter, regardless of case
            -   Should grab all labeled IPs regardless of word or spelling
    -   [a-pA-PtT]
        -   EXAMPLE: `sed -n '/[a-pA-PtT]/p' file2.txt`
            -   A VERY CONTRIVED example, but...

-   BRE: Special Character Classes

-   specialCharacterClasses.txt
-   EXAMPLE: `sed -n '/[[:alpha:]]/p' passwords.txt`
-   EXAMPLE: `sed -n '/^[[:digit:]]/p' passwords.txt`

-   BRE: Asterisk (*)

-   Character directly before the asterisk must exist ZERO OR MORE times
-   Can be used with the dot(.)
    -   ANY character
-   Can be used with Character Classes `sed -n '/d[aeiou]\*ne/p' food.txt`

-   ERE: Question Mark (?)

-   Character directly before the question mark must exist ZERO OR ONE times

-   ERE: Plus Sign (+)

-   Character directly before the plus must exist ONE OR MORE times
    -   Must exist at least once!
    -   EXAMPLE: `echo "This is a bad sentence" | gawk '/b[aeiou]+d/' {print $0}`
        -   Now look for "baad", "baaaad", "beed", "biiiiiiid"
        -   Great for slurping up unknown amounts of whitespace chars

-   ERE: Curly Braces or Interval {}

-   Also looks for repetition, but sets limits
    -   EXAMPLE: `grep -E 'go{1,2}d' file3.txt`
        -   {1 = the minimum occurrences, 2 = maximum occurrences}

-   ERE: Logical OR (|)

-   Looks for this expression OR that expression
    -   EXAMPLE: `grep -E 'good|bad' file3.txt`

-   ERE: Expression Grouping

-   Allows you to use multiple Expressions
    -   Employs the Parentheses ()
    -   EXAMPLE: `gawk '/(p|P).(e|E).*/{print $0}' file2.txt'`
        -   Finds ALL commonly misspelled iterations of production
        -   Start with "p" or "P"
        -   Next is any character, denoted by the dot
        -   Then must come an "e" or "E"
        -   Next is any character, denoted by the dot
        -   Finally, anything string of chars, denoted by the asterisk
        -   Expression in example also finds *plea* and *prey* etc...