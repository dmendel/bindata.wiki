# BinData - Parsing Binary Data in Ruby

BinData provides a declarative way to read and write structured binary data.

## Wiki under construction

I'm currently converting the manual into wiki format.  Until it's complete, you can view the original at
http://bindata.rubyforge.org/manual.html

## Navigation

* [Installation](wiki/Installation)
* [Overview](wiki/Overview)
* [Records](wiki/Records)
* [Primitive Types](wiki/PrimitiveTypes)
* [Compound Types](wiki/CompoundTypes)
* [Common Operations](wiki/CommonOperations)
* [AdvancedTopics](wiki/AdvancedTopics)
* [FAQ](wiki/FAQ)
* [Alternatives](wiki/Alternatives)

## What is it for?

Do you ever find yourself writing code like this?

```ruby
io = File.open(...)
len = io.read(2).unpack("v")[0]
name = io.read(len)
width, height = io.read(8).unpack("VV")
puts "Rectangle #{name} is #{width} x #{height}"
```

It's ugly, violates DRY and feels like you're writing Perl, not Ruby.

There is a better way.

```ruby
class Rectangle < BinData::Record
  endian :little
  uint16 :len
  string :name, :read_length => :len
  uint32 :width
  uint32 :height
end

io = File.open(...)
r = Rectangle.read(io)
puts "Rectangle #{r.name} is #{r.width} x #{r.height}"
```

BinData makes it easy to specify the structure of the data you are
manipulating.

It supports all the common datatypes that are found in structured binary
data. Support for dependent and variable length fields is built in. 

Last updated: 2013-05-17

## License

BinData is released under the same license as Ruby.

Copyright &copy; 2007 - 2013 [Dion Mendel](mailto:dion@lostrealm.com)