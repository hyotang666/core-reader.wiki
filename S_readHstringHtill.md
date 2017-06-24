# READ-STRING-TILL
## Description:

### syntax
(READ-STRING-TILL pred
		  &optional
		  (\*standard-input\* \*standard-input\*)
		  (eof-error-p t)
		  (eof-value nil)
		  (consume nil)
		  (include nil))
=> result

```lisp
#?(read-string-till(lambda(c)(char= #\space c)))
=> "foo"
```

```lisp
#?(read-string-till #'digit-char-p)
=> "foo bar "
```

## Arguments and Values:

pred := function-designator as (function(t)generarized-boolean),

otherwise error

```lisp
#?(read-string-till :not-function-designator)
:signals error
,:ignore-signals warning
```

*standard-input* := input stream, otherwise error.

```lisp
#?(read-string-till #'digit-char-p *standard-output*)
:signals error
```

```lisp
#?(read-string-till #'digit-char-p "hogehoge")
:signals error
,:lazy T
```

eof-error-p := boolean which specifies to signal error or not, when reach end of file.

The default is T.

```lisp
#?(with-input-from-string(*standard-input* "")
    (read-string-till (lambda(c)(char= c #\null))))
:signals end-of-file
```

```lisp
#?(with-input-from-string(*standard-input* "")
    (read-string-till (lambda(c)(char= c #\null)) *standard-input* nil))
=> NIL
```

NOTE! - Even if reach end of file, if have contents, return it successfully.

```lisp
#?(read-string-till (lambda(c)(char= c #\null)))
=> "foo bar 666 bazz'"
```

eof-value := T, returned when reach end of file.

The default is nil.

```lisp
#?(with-input-from-string(s "")
    (read-string-till (lambda(c)(char= c #\null)) s nil :default))
=> :default
```

consume := boolean, specify consumes character which satisfies PRED.

The default is nil.

```lisp
#?(flet((spacep()
	  (lambda(c)(char= c #\space))))
    (values (read-string-till (spacep))
	    (read-string-till (spacep))))
:values ("foo" "")
,:test equal
```

```lisp
#?(flet((spacep()
	  (lambda(c)(char= c #\space))))
    (values (read-string-till (spacep) *standard-input* t t t)
	    (read-string-till (spacep))))
:values ("foo" "bar")
,:test equal
```

include := boolean, specify consumed character is included in result.

The default is T.

```lisp
#?(flet((spacep()
	  (lambda(c)(char= c #\space))))
    (values (read-string-till (spacep) *standard-input* t t t t)
	    (read-string-till (spacep))))
:values ("foo " "bar")
,:test equal
```

result := (or string T) Normally string is expected, but when eof-value specified.

## Affected By:

`*standard-input*`

## Side-Effects:

Consume contents of `*standard-input*`

## Notes:

## Exceptional-Situations:

