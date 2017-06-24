# DELIMITER
## Description:

Return delimiter predicate.

### syntax
(DELIMITER delimiters)
=> result

```lisp
#?(delimiter "abcd")
:be-the function
```

## Arguments and Values:

delimiters := vector, which includes character and must sorted.

when not vector, signals an error when called.

```lisp
#?(delimiter '(#\a #\b #\c #\d))
=> unspecified
```

```lisp
#?(funcall(delimiter '(#\a #\b #\c #\d))#\a)
:signals type-error
,:ignore-signals warning
```

when element is not character, signals an error when called.

```lisp
#?(delimiter #(not character elt))
=> unspecified
```

```lisp
#?(funcall (delimiter #(not character elt)) #\a)
:signals type-error
```

when vector is not sorted, unspecified.

```lisp
#?(delimiter "asdf")
:be-the function
```

```lisp
#?(funcall (delimiter "asdf") #\a)
=> unspecified
```

result := function as (function(T)boolean)

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

