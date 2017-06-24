# CHAR-PRED
## Description:

Return function which test char=.

### syntax
(CHAR-PRED char &optional check)
=> result

```lisp
#?(char-pred #\a)
:be-the function
```

```lisp
#?(funcall (char-pred #\a) #\a)
=> T
```

```lisp
#?(funcall (char-pred #\a) #\b)
=> NIL
```

## Arguments and Values:

char := character which means target.

if not character, signals an error.

```lisp
#?(char-pred "a")
:signals type-error
,:ignore-signals warning
```

check := boolean which specify return function should test argument is character or not.

The default is NIL.

```lisp
#?(funcall (char-pred #\a) :not-character)
:signals type-error
```

```lisp
#?(funcall (char-pred #\a T) :not-character)
=> NIL
```

result := function as (function(character)boolean)

## Affected By:

none

## Side-Effects:

none

## Notes:

## Exceptional-Situations:

