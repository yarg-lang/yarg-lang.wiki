# Yarg Types

Yarg tracks types for variables and values. It provides a universal value type  ('any') that can have any type assigned to it. The representation of this type is opaque, and private to the implementation.

Yarg also provides a range of types whose representation is documented, and designed to be useful on the hardware platform in use. Currently those are: int8, uint8, int16, uint16, int32, uint32, int64, uint64, float64, address.

Composite types (arrays, structs and pointers) have an opaque representation, unless all of their members are from the documented ('placeable') set of types above. In that case, they composite type will also have a documented in-memory representation.