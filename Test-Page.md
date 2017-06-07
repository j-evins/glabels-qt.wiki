DRAFT gLabels Substitution Field Specification
===========================
This specification describes gLabels substitution fields.  Substitution fields can be embedded in the data of gLabels text and barcode objects.  When printing, these fields are replaced with their respective values.  Fields can represent document merge fields or built-in variables. 

Syntax
---------
The general syntax of a substitution field is

```ebnf
substitution-field = "${" field-name [ ":" modifiers ] "}" ;
modifiers          = modifier [ ":" modifiers ] ;
modifier           = format-modifier | default-value-modifier ;
```

The most common format for a substituion field is `${ <field_name> }`.  An example of substitution fields in a text object:

```
${FIRST_NAME} ${LAST_NAME}
${ADDR1}
${ADDR2}
${CITY} ${STATE}, ${ZIP}
```

Document Merge Fields
---------------------
Document merge fields are the primary source of substitution fields.  A document merge field represents a field from an external data source, such as a CSV file.

Built-In Variables
------------------
### LABEL_NUMBER
### PAGE_NUMBER
### DATE
### TIME

Modifiers
---------
### Format-Modifier (`%`)
A format modifier is a subset of a single printf format placeholder.  Its syntax is

```ebnf
format-modifier = "%" [ flags ][ width ][ "." precision ] type ;
```

#### Flags
The Flags field can be zero or more (in any order) of:

Character   | Description
------------|------------
`-` (minus) | Left-align the output of this placeholder. (the default is to right-align the output).
`+` (plus)  | Prepends a plus for positive signed-numeric types. positive = +, negative = -. (the default doesn't prepend anything in front of positive numbers).
` ` (space) | Prepends a space for positive signed-numeric types. positive =  , negative = -. This flag is ignored if the + flag exists. (the default doesn't prepend anything in front of positive numbers).
`0` (zero)  | When the 'width' option is specified, prepends zeros for numeric types. (the default prepends spaces). For example, printf("%2X",3) produces  3, while printf("%02X",3) produces in 03.

#### Width
The Width field specifies a minimum number of characters to output, and is typically used to pad fixed-width fields in tabulated output, where the fields would otherwise be smaller, although it does not cause truncation of oversized fields.

#### Precision
The Precision field usually specifies a maximum limit on the output, depending on the particular formatting type. For floating point numeric types, it specifies the number of digits to the right of the decimal point that the output should be rounded. For the string type, it limits the number of characters that should be output, after which the string is truncated.

#### Type
The Type field can be any of:

Character | Description
----------|--------------
`d`, `i`  | integer value as a signed decimal number. %d and %i are synonymous.
`u`       | integer value as an unsigned decimal number.
`f`, `F`  | floating point value in normal (fixed-point) notation. f and F only differs in how the strings for an infinite number or NaN are printed (inf, infinity and nan for f, INF, INFINITY and NAN for F).
`e`, `E`  | floating point value in standard form ([-]d.ddd e[+/-]ddd). An E conversion uses the letter E (rather than e) to introduce the exponent. The exponent always contains at least two digits; if the value is zero, the exponent is 00.
`g`, `G`  | floating point value in either normal or exponential notation, whichever is more appropriate for its magnitude. g uses lower-case letters, G uses upper-case letters. This type differs slightly from fixed-point notation in that insignificant zeroes to the right of the decimal point are not included. Also, the decimal point is not included on whole numbers.
`x`, `X`  | integer value as an unsigned hexadecimal number. x uses lower-case letters and X uses upper-case.
`o`       | integer value as an unsigned octal number.
`s`       | string value.

### Default-Value-Modifier (`=`)
The default value modifier is used to set a default value for the field if its value is undefined.  It can also be used to set the initial value of some built-in variables, such as `${LABEL_NUMBER}`. Its syntax is

```ebnf
default-value-modifier = "=" value ;
```

Several characters must be backslash-escaped if they are included in value.  These are `:`, `}`, and `\`.

Escape sequence | actual character
----------------|-----------------
`\:`            | colon `:`
`\}`            | right bracket `}`
`\\`            | backslash `\`
