At first, I thought I'd use a table, the same as `flipTable` and `weirdTable`, but I *should* be able to add/subtract an offset instead?

Based on the [Uppercase table at fileformat.info](http://www.fileformat.info/info/unicode/category/Lu/list.htm), Lowercase [LATIN SMALL LETTER A](http://www.fileformat.info/info/unicode/char/0061/index.htm) is `U+0061`. 
[MATHEMATICAL SCRIPT SMALL A](http://www.fileformat.info/info/unicode/char/1d4b6/index.html) is `U+1D4B6`. It should be possible to calculate the difference between these:


```
>>> 0x1D4B6
119990
>>> 119990-119899
91
>>> 0x61
97
>>> 119990-97
119893
>>> 
```

So the difference between `𝒶` and `a` is (decimal) `119893`

However it doesn't carry between cases.  The difference between `𝒜` ([MATHEMATICAL SCRIPT CAPITAL A](http://www.fileformat.info/info/unicode/char/1d49c/index.html)), `U+1D49C`, and `A` ([LATIN CAPITAL LETTER A](http://www.fileformat.info/info/unicode/char/0041/index.html)), `U+0041`, is (decimal) `119899`:

```
>>> 0x1D49C
119964
>>> 0x41
65
>>> 119964-65
119899
```

again, in hex:

```
>>> hex(0x1d4b6-0x0061)
'0x1d455'
>>> hex(0x1d49c-0x0041)
'0x1d45b'
>>> 
```

a difference between the differences, of 6. So, either the code will need to judge if it's converting upper or lower and then make the right difference, or else I'll have to have a table.

----


Ah, but above are the Unicode the *codepoints*. The javascript requires the UTF-8 encodings.

In UTF-8, MATHEMATICAL SCRIPT SMALL A (U+1D4B6) is encoded to `09d92b6`
and MATHEMATICAL SCRIPT CAPITAL A (U+1D49C) is `f09d929c`

Quite a big difference between the offsets:

```
>>> hex(0x09d92b6-0x61)
'0x9d9255'
>>> hex(0xf09d929c-0x41)
'0xf09d925b'
>>> hex(0xf09d925b-0x9d9255)
'0xf0000006'
>>>
```

So, still use a table, but with the UTF-8 encodings, not the Unicode codepoints.


----

Hmm, only, the UTF-8 codepoint doesn't work.  [Does Javascript have a unicode problem](https://mathiasbynens.be/notes/javascript-unicode)? (I'm hoping not...)


It kinda-sorta-is.  So, going with hard-coded.