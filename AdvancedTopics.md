### Navigation

* [Table of Contents](Home)
* [Prev (Common Operations)](CommonOperations)
    * [Namespaces](#namespaces)
    * [Debugging](#debugging)
    * [Parameterizing Types](#parameterizing-user-defined-types)
    * [Extending existing Types](#extending-existing-types)
    * [Dynamically creating Types](#dynamically-creating-types)
    * [Advanced Bitfields](#advanced-bitfields)
* [Next (Advanced IO)](AdvancedIO)

---------------------------------------------------------------------------

## Namespaces

Namespaces are a common solution to the problem of too many names.  Here is
how BinData addresses the problem.

BinData types are named based on their full class name.

```ruby
# named mod1_mod2_foo
class Mod1::Mod2::Foo < BinData::Record
end

module Mod3
  module Mod4
    # named mod3_mod4_bar
    class Bar < BinData::Record
    end
  end
end
```

The obvious downside to this is a verbose class declaration.  BinData allows
shortend names by walking the Ruby module hierarchy towards the root.

```ruby
class Mod1::Mod2::MyClass < BinData::Record
  foo :a            # All these variants
  mod2_foo :b       # refer to
  mod1_mod2_foo :c  # Mod1::Mod2::Foo
end
```

BinData declarations can use declarations from different modules

```ruby
class Mod1::MyRecord < BinData::Record
  mod2_foo :a
  mod3_mod4_bar :b
  mod3_mod4_bar :c
  mod3_mod4_bar :d
end  
```

BinData provides the `search_namespace` keyword to help DRY up the verbosity.
```ruby
class Mod1::MyRecord < BinData::Record
  search_namespace "Mod2", "Mod3::Mod4"
  foo :a
  bar :b
  bar :c
  bar :d
end
```

`search_namespace` provides a similar function to the [`endian`](Records#specifying-default-endian) keyword.  Whereas
[`endian`](Records#specifying-default-endian) allows the suffix of a type to be omitted, `search_namespace` allows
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
  array :d, initial_length: 6, type: :bit1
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
  string :a, read_length: 5
  rest   :rest
end

obj = A.read("abcdefghij")
obj.a #=> "abcde"
obj.rest #=> "fghij"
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
  string :a, read_length: 10
  string :b, read_length: 10
  string :c, read_length: 10
end

obj = Testing.read(("a" * 10) + ("b" * 10) + ("c" * 10))
obj.snapshot #=> {"c"=>"cccccccccc"}
obj.to_binary_s #=> "aaaaaaaaaabbbbbbbbbbcccccccccc"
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

  uint8 :num, value: -> { vertices.length }
  array :vertices, initial_length: :num_vertices do
    int8 :x
    int8 :y
  end
end

triangle = Polygon.new
    #=> raises ArgumentError: parameter 'num_vertices' must be specified in Polygon

triangle = Polygon.new(num_vertices: 3)
triangle.snapshot #=> {"num" => 3, "vertices" =>
                         [{"x"=>0, "y"=>0}, {"x"=>0, "y"=>0}, {"x"=>0, "y"=>0}]}
```

### Default Parameters

Default parameters are optional.  These parameters have a default value
that may be overridden when an instance of the type is created.

```ruby
class Phrase < BinData::Primitive
  default_parameter number: "three"
  default_parameter adjective: "blind"
  default_parameter noun: "mice"

  stringz :a, initial_value: :number
  stringz :b, initial_value: :adjective
  stringz :c, initial_value: :noun

  def get; "#{a} #{b} #{c}"; end
  def set(v)
    if /(.*) (.*) (.*)/ =~ v
      self.a, self.b, self.c = $1, $2, $3
    end
  end
end

obj = Phrase.new(number: "two", adjective: "deaf")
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
  default_parameters type: :uint16be, initial_length: 5
end

arr = IntArray.new
arr.size #=> 5
```

The initial length can be overridden at initialisation time.

```ruby
arr = IntArray.new(initial_length: 8)
arr.size #=> 8
```

We can also use the block form syntax:

```ruby
class IntArray < BinData::Array
  endian :big
  default_parameter initial_length: 5

  uint16
end
```

## Dynamically creating Types

Sometimes the format of a record is not known until runtime.  You can use the
`BinData::Struct` class to dynamically create a new type.  To be able to reuse
this type, you can give it a name.

```ruby
# Dynamically create my_new_type
BinData::Struct.new(name: :my_new_type,
                    fields: [ [:int8, :a], [:int8, :b] ])

# Create an array of these types
array = BinData::Array.new(type: :my_new_type)
```

## Advanced Bitfields

Most types in a record are byte oriented.
[Bitfields](PrimitiveTypes#bit_based_integers) allow access to individual bits
in an octet stream.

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
  string   :b, length: 2  # note: byte-aligned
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
  bit_string  :b, length: 2
  bit1        :c
  bit_int16le :d
  bit3        :e
end

obj = PackedRecord.read("\xff" * 10)
obj.to_binary_s #=> "\377\377\377\377\377"
```

---------------------------------------------------------------------------
* [Prev (Common Operations)](CommonOperations)
* [Next (Advanced IO)](AdvancedIO)
