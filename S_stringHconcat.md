# STRING-CONCAT
## Description:

concatenate strings.

Less feature, but faster than `UIOP/UTILITY:REDUCE/STRCAT`

### syntax
(STRING-CONCAT list)
=> result

```lisp
#?(string-concat '(#\a #\b "cd"))
=> "abcd"
```

## Arguments and Values:

list := list which contains character or string.

If not list, an condition is signaled.

```lisp
#?(string-concat #(#\a #\b "cd"))
:signals error
,:ignore-signals warning
```

If element is not (or character string), an error is signaled.

```lisp
#?(string-concat '(not (or character string)))
:signals error
```

result := string

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

