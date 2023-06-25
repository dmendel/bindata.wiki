### Navigation

* [Table of Contents](Home)
* [Prev (Advanced IO)](AdvancedIO)
    * [How do I use string encodings with BinData?](#how-do-i-use-string-encodings-with-bindata)
    * [How do I speed up initialization?](#how-do-i-speed-up-initialization)
    * [How do I model this complex nested format?](#how-do-i-model-this-complex-nested-format)
    * [How do I seek around in the data stream?](#how-do-i-seek-around-in-the-data-stream)
    * [I use windows and I'm getting weird results](#i-use-windows-and-im-getting-weird-results)
* [Next (Alternatives)](Alternatives)

---------------------------------------------------------------------------
## How do I use string encodings with BinData?

BinData will internally use 8bit binary strings to represent the data.
You do not need to worry about converting between encodings.

If you wish BinData to present string data in a specific encoding, you
can override `#snapshot` as illustrated below:

```ruby
class UTF8String < BinData::String
  def snapshot
    super.force_encoding('UTF-8')
  end
end

str = UTF8String.new("\xC3\x85\xC3\x84\xC3\x96")
str #=> "ÅÄÖ"
str.to_binary_s #=> "\xC3\x85\xC3\x84\xC3\x96"
```

## How do I speed up initialization?

I'm doing this and it's slow.

```ruby
999.times do |i|
  foo = Foo.new(:bar => "baz")
  ...
end
```

BinData is optimized to be declarative.  For imperative use, the
above naïve approach will be slow.  Below are faster alternatives.

The fastest approach is to reuse objects by calling `#clear` instead of
instantiating more objects.

```ruby
foo = Foo.new(:bar => "baz")
999.times do
  foo.clear
  ...
end
```

If you can't reuse objects, then consider the prototype pattern.

```ruby
prototype = Foo.new(:bar => "baz")
999.times do
  foo = prototype.new
  ...
end
```

The prefered approach is to be declarative.

```ruby
class FooList < BinData::Array
  default_parameter :initial_length => 999

  foo :bar => "baz"
end

array = FooList.new
array.each { ... }
```

## How do I model this complex nested format?

A common pattern in file formats and network protocols is
[type-length-value](http://en.wikipedia.org/wiki/Type-length-value).  The
`type` field specifies how to interpret the `value`.  This gives a way to
dynamically structure the data format.  An example is the TCP/IP protocol
suite.  An IP datagram can contain a nested TCP, UDP or other packet type as
decided by the `protocol` field.

Modelling this structure can be difficult when the nesting is recursive, e.g.
IP tunneling.  Here is an example of the simplest possible recursive TLV structure,
a [list that can contains atoms or other
lists](http://github.com/dmendel/bindata/blob/master/examples/list.rb).

## How do I seek around in the data stream?

See [Multi-pass I/O](AdvancedIO#multi-pass-io).

## I use windows and I'm getting weird results

Windows defaults to opening files in text mode, which performs translations
on the data when reading or writing.  Ensure you open files in
[binary mode](https://ruby-doc.org/core/File.html#class-File-label-Data+Mode)

---------------------------------------------------------------------------
* [Prev (Advanced IO)](AdvancedIO)
* [Next (Alternatives)](Alternatives)
