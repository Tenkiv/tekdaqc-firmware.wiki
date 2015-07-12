## Brief Description
This definition reference is for all boards of design revision C through E. All messages are preceded by a header defining what data follows. In some cases, such as debug messages, no data will follow. Headers will always be preceded by at least 1 set of windows style new lines (`\n\r`) but there could be more. Data attached to a header will immediately follow the header and be terminated with the ASCII Unit Separator (`0x1F`) character prior to any new line characters. Each block of data is immediately followed by an ASCII Record Separator (`0x1E`) character. 

## Component Key
The headers and data contain variable length data which should always be treated the same based on its type. These types are specified in the header definitions below with symbols. These symbols are defined here:
* String: `%s`
* Integer: `%i`
* Unsigned Long: `%l`
* Single Precision Float: `%f`

## Header Definitions

* Analog Input Data
```
?A%i\n\r
%l, %i\0x1E\n\r
```

* Digital Input Data
```
?D%i\n\r
%l, %s\0x1E\n\r
```

* Digital Output Data
```
--------------------\n\r
Digital Output\n\r
\Value: %s\n\r
--------------------\n\r
```

* Debug Message
```
--------------------\n\r
Debug Message\n\r
\tMessage: %s\n\r
--------------------\n\r
```

* Error Message
```
--------------------\n\r
Error Message\n\r
\tMessage: %s\n\r
--------------------\n\r
```

* Status Message
```
--------------------\n\r
Status Message\n\r
\tMessage: %s\n\r
--------------------\n\r
```