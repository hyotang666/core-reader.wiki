# READ-DELIMITED-STRING
## Description:

Read delimited strimg.

### syntax
(READ-DELIMITED-STRING end-char &optional (\*standard-input\* \*standard-input\*))
=> result

```lisp
#?(read-delimited-string #\space)
=> " foo] "
```

## Arguments and Values:

end-char := character which is delimiter, otherwise error

```lisp
#?(read-delimited-string :not-character)
:signals type-error
,:lazy T
```

*standard-input* := input stream, otherwise error

```lisp
#?(read-delimited-string #\space *standard-output*)
:signals error
```

result := string

## Affected By:

`*standard-input*`

## Side-Effects:

Consume stream contents.

## Notes:

Escaped character is ignored.

```lisp
#?(read-delimited-string #\')
=> "'foo] bar 666 \\'bazz'"
```

## Exceptional-Situations:

When reach end of file, signals an error

```lisp
#?(read-delimited-string #\`)
:signals end-of-file
```

