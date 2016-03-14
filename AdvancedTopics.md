### Navigation

* [Prev](CommonOperations)
    * [Namespaces](#wiki-namespaces)
    * [Debugging](#wiki-debugging)
    * [Buffers](#wiki-buffers)
    * [Parameterizing Types](#wiki-parameterizing-user-defined-types)
    * [Extending existing Types](#wiki-extending-existing-types)
    * [Dynamically creating Types](#wiki-dynamically-creating-types)
    * [Skipping over unused data](#wiki-skipping-over-unused-data)
    * [Determining stream length](#wiki-determining-stream-length)
    * [Advanced Bitfields](#wiki-advanced-bitfields)
* [Next](FAQ)

---------------------------------------------------------------------------

## Namespaces

Namespaces are a common solution to the problem of too many names.  Here is
how BinData addresses the problem.

BinData types are named based on their class name.  Any module hierarchy is
ignored, which results in a flat namespace.  Any desired namespace
hierarchy must be explicitly encoded into the classname by the user.

```ruby
class Ns1Foo < BinData::Record
end

class Ns1Bar < BinData::Record
end

class Ns2Foo < BinData::Record
end
```

The obvious downside to this is a verbose class declaration.
```ruby
class MyClass < BinData::Record
  ns2_foo :a
  ns1_bar :b
  ns2_foo :c
end
```

BinData provides the `search_prefix` keyword to help DRY up the verbosity.
```ruby
class MyClass < BinData::Record
  search_prefix ns2, ns1
  foo :a   # searches for ns2_foo then ns1_foo => resolves to ns2_foo
  bar :b   # searches for ns2_bar then ns1_bar => resolves to ns1_bar
  foo :c
end
```

`search_prefix` provides a similar function to the [`endian`](Records#specifying-default-endian) keyword.  Whereas
[`endian`](Records#specifying-default-endian) allows the suffix of a type to be omitted, `search_prefix` allows
omission of the prefix.

## Debugging

BinData includes several features to make it easier to debug
declarations.

### Tracing

BinData has the ability to trace the results of reading a data
structure.

```ruby
class A < BinData::Record
  int8  :a
  bit4  :b
  bit2  :c
  array :d, :initial_length => 6, :type => :bit1
end

BinData::trace_reading do
  A.read("\373\225\220")
end
```

Results in the following being written to `STDERR`.

```ruby
obj.a => -5
obj.b => 9
obj.c => 1
obj.d[0] => 0
obj.d[1] => 1
obj.d[2] => 1
obj.d[3] => 0
obj.d[4] => 0
obj.d[5] => 1
```

### Rest

The rest keyword will consume the input stream from the current position
to the end of the stream.

```ruby
class A < BinData::Record
  string :a, :read_length => 5
  rest   :rest
end

obj = A.read("abcdefghij")
obj.a #=> "abcde"
obj.rest #=" "fghij"
```

### Hidden fields

The typical way to view the contents of a BinData record is to call
`#snapshot` or `#inspect`.  This gives all fields and their values.  The
`hide` keyword can be used to prevent certain fields from appearing in
this output.  This removes clutter and allows the developer to focus on
what they are currently interested in.

```ruby
class Testing < BinData::Record
  hide :a, :b
  string :a, :read_length => 10
  string :b, :read_length => 10
  string :c, :read_length => 10
end

obj = Testing.read(("a" * 10) + ("b" * 10) + ("c" * 10))
obj.snapshot #=> {"c"=>"cccccccccc"}
obj.to_binary_s #=> "aaaaaaaaaabbbbbbbbbbcccccccccc"
```

## Buffers

A buffer is a block of bytes of fixed size. Buffers are useful when you don't
wish to manually calculate padding or if you know the size of the data but not
the exact contents.

Here we have a collection of various fields that are contained within a 100
byte block. The fields don't total 100 bytes so we need to add padding.

```ruby
class MyRecord < BinData::Record
  endian :little

  struct :one_hundred_bytes
    uint8  :a
    string :b, :length => 10
    uint16 :c
    ...
    string :padding, :length => lambda { 100 - padding.rel_offset }
  end
end
```

Using a buffer removes the need to calculate this padding.

```ruby
class MyRecord < BinData::Record
  endian :little

  buffer :one_hundred_bytes, :length => 100
    uint8  :a
    string :b, :length => 10
    uint16 :c
    ...
  end
end
```

A buffer is also useful when there is an array defined by number of bytes
rather than number of elements.

```ruby
class StringTable < BinData::Record
  uint16le :table_size_in_bytes
  buffer :strings, :length => :table_size_in_bytes do
    array :type => :stringz, :read_until => :eof
  end
end
```

## Parameterizing User Defined Types

All BinData types have parameters that allow the behaviour of an object
to be specified at initialization time.  User defined types may also
specify parameters.  There are two types of parameters: mandatory and
default.

### Mandatory Parameters

Mandatory parameters must be specified when creating an instance of the
type.

```ruby
class Polygon < BinData::Record
  mandatory_parameter :num_vertices

  uint8 :num, :value => lambda { vertices.length }
  array :vertices, :initial_length => :num_vertices do
    int8 :x
    int8 :y
  end
end

triangle = Polygon.new
    #=> raises ArgumentError: parameter 'num_vertices' must be specified in Polygon

triangle = Polygon.new(:num_vertices => 3)
triangle.snapshot #=> {"num" => 3, "vertices" =>
                         [{"x"=>0, "y"=>0}, {"x"=>0, "y"=>0}, {"x"=>0, "y"=>0}]}
```

### Default Parameters

Default parameters are optional.  These parameters have a default value
that may be overridden when an instance of the type is created.

```ruby
class Phrase < BinData::Primitive
  default_parameter :number => "three"
  default_parameter :adjective => "blind"
  default_parameter :noun => "mice"

  stringz :a, :initial_value => :number
  stringz :b, :initial_value => :adjective
  stringz :c, :initial_value => :noun

  def get; "#{a} #{b} #{c}"; end
  def set(v)
    if /(.*) (.*) (.*)/ =~ v
      self.a, self.b, self.c = $1, $2, $3
    end
  end
end

obj = Phrase.new(:number => "two", :adjective => "deaf")
obj.to_s #=> "two deaf mice"
```

## Extending existing Types

Sometimes you wish to create a new type that is simply an existing type
with some predefined parameters.  Examples could be an array with a
specified type, or an integer with an initial value.

This can be achieved by subclassing the existing type and providing
default parameters.  These parameters can of course be overridden at
initialisation time.

Here we define an array that contains big endian 16 bit integers.  The
array has a preferred initial length.

```ruby
class IntArray < BinData::Array
  default_parameters :type => :uint16be, :initial_length => 5
end

arr = IntArray.new
arr.size #=> 5
```

The initial length can be overridden at initialisation time.

```ruby
arr = IntArray.new(:initial_length => 8)
arr.size #=> 8
```

We can also use the block form syntax:

```ruby
class IntArray < BinData::Array
  endian :big
  default_parameter :initial_length => 5

  uint16
end
```

## Dynamically creating Types

Sometimes the format of a record is not known until runtime.  You can use the
`BinData::Struct` class to dynamically create a new type.  To be able to reuse
this type, you can give it a name.

```ruby
# Dynamically create my_new_type
BinData::Struct.new(:name => :my_new_type,
                    :fields => [ [:int8, :a], [:int8, :b] ])

# Create an array of these types
array = BinData::Array.new(:type => :my_new_type)
```

## Skipping over unused data

Some structures contain binary data that is irrelevant to your purposes.

Say you are interested in 50 bytes of data located 10 megabytes into the
stream.  One way of accessing this useful data is:

```ruby
class MyData < BinData::Record
  string :length => 10 * 1024 * 1024
  string :data, :length => 50
end
```

The advantage of this method is that the irrelevant data is preserved
when writing the record.  The disadvantage is that even if you don't care
about preserving this irrelevant data, it still occupies memory.

If you don't need to preserve this data, an alternative is to use
`skip` instead of `string`.  When reading it will seek over the irrelevant
data and won't consume space in memory.  When writing it will write
`:length` number of zero bytes.

```ruby
class MyData < BinData::Record
  skip :length => 10 * 1024 * 1024
  string :data, :length => 50
end
```

Skip also has a `:to_abs_offset` convenience option as an alternative to
`:length:`.  It will advance the stream to the given absolute offset.  Skipping
backwards is not supported.  If you need to skip backwards then you must do
this outside of BinData.

## Determining stream length

Some file formats don't use length fields but rather read until the end
of the file.  The stream length is needed when reading these formats.  The
`count_bytes_remaining` keyword will give the number of bytes remaining in the
stream.

Consider a string followed by a 2 byte checksum.  The length of the string is
not specified but is implied by the file length.

```ruby
class StringWithChecksum < BinData::Record
  count_bytes_remaining :bytes_remaining
  string :the_string, :read_length => lambda { bytes_remaining - 2 }
  int16le :checksum
end
```

These file formats only work with seekable streams (e.g. files).  These formats
do not stream well as they must be buffered by the client before being
processed.  Consider using an explicit length when creating a new file format
as it is easier to work with.

## Advanced Bitfields

Most types in a record are byte oriented.  [Bitfields](#bit_based_integers)
allow access to individual bits in an octet stream.

Sometimes a bitfield has unused elements such as

```ruby
class RecordWithBitfield < BinData::Record
  bit1 :foo
  bit1 :bar
  bit1 :baz
  bit5 :unused

  stringz :qux
end
```

The problem with specifying an unused field is that the size of this
field must be manually counted.  This is a potential source of errors.

BinData provides a shortcut to skip to the next byte boundary with the
`resume_byte_alignment` keyword.

```ruby
class RecordWithBitfield < BinData::Record
  bit1 :foo
  bit1 :bar
  bit1 :baz
  resume_byte_alignment

  stringz :qux
end
```

Occasionally you will come across a format where primitive types (string
and numerics) are not aligned on byte boundaries but are to be packed in
the bit stream.

```ruby
class PackedRecord < BinData::Record
  bit4     :a
  string   :b, :length => 2  # note: byte-aligned
  bit1     :c
  int16le  :d                # note: byte-aligned
  bit3     :e
end

obj = PackedRecord.read("\xff" * 10)
obj.to_binary_s #=> "\360\377\377\200\377\377\340"
```

The above declaration does not work as expected because BinData's
internal strings and integers are byte-aligned.  We need bit-aligned
versions of `string` and `int16le`.

```ruby
class BitString < BinData::String
  bit_aligned
end

class BitInt16le < BinData::Int16le
  bit_aligned
end

class PackedRecord < BinData::Record
  bit4        :a
  bit_string  :b, :length => 2
  bit1        :c
  bit_int16le :d
  bit3        :e
end

obj = PackedRecord.read("\xff" * 10)
obj.to_binary_s #=> "\377\377\377\377\377"
```
