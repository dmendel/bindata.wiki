### Navigation

* [Prev](Installation)
* [Next](Records)

-----------------------------------------------------------
## Overview

BinData declarations are easy to read.  Here's an example.

```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
  uint8   :len
  array   :data, :type => :int32be, :initial_length => :len
end
```

This fancy format describes the following collection of data:

`:comment`
:   A zero terminated string

`:len`
:   An unsigned 8bit integer

`:data`
:   A sequence of unsigned 32bit big endian integers.  The number of
    integers is given by the value of `:len`

The BinData declaration matches the English description closely.
Compare the above declaration with the equivalent `#unpack` code to read
such a data record.

```ruby
def read_fancy_format(io)
  comment, len, rest = io.read.unpack("Z*Ca*")
  data = rest.unpack("N#{len}")
  {:comment => comment, :len => len, :data => *data}
end
```

The BinData declaration clearly shows the structure of the record.  The
`#unpack` code makes this structure opaque.

The general usage of BinData is to declare a structured collection of
data as a user defined record.  This record can be instantiated, read,
written and manipulated without the user having to be concerned with the
underlying binary data representation.
