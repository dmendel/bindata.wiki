### Navigation

* [Table of Contents](Home)
* [Prev (Installation)](Installation)
* [Next (Records)](Records)

-----------------------------------------------------------
## Quick Start

Stop writing code like this.

```ruby
def read_fancy_format(io)
  comment, len, rest = io.read.unpack("Z*Ca*")
  data = rest.unpack("N#{len}")
  {:comment => comment, :len => len, :data => *data}
end
```

Instead, write code like this.

```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
  uint8   :len
  array   :data, type: :int32be, initial_length: :len
end
```

### Creating a Record

Start by subclassing [`BinData::Record`](Records).
```ruby
class MyFancyFormat < BinData::Record
end
```

Begin to add fields for each attribute of the file format.
```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
end
```

Most fields will be [primitive types (numbers and strings)](PrimitiveTypes).
```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
  uint8   :len
end
```

You will also use compound types such as [arrays](CompoundTypes#Arrays), [nested records](Records#nested-records) or [choices](CompoundTypes#Choices), as well as parameters specifying [dependent fields](Records#dependencies-between-fields).
```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
  uint8   :len, value: -> { data.length }
  array   :data, type: :int32be, initial_length: :len
end
```

Once you're created your new subclass, there are [common operations](CommonOperations) to perform.
```ruby
class MyFancyFormat < BinData::Record
  stringz :comment
  uint8   :len, value: -> { data.length }
  array   :data, type: :int32be, initial_length: :len
end

obj = MyFancyFormat.new
obj.comment = "this is my comment"
obj.data = [2, 4, 6]
obj.to_binary_s #=> "this is my comment\x00\x03\x00\x00\x00\x02\x00\x00\x00\x04\x00\x00\x00\x06"
```

-----------------------------------------------------------
* [Prev (Installation)](Installation)
* [Next (Records)](Records)
