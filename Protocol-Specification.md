## This page is used to describe the protocol specification.

- `bin` is a simple binary format made mainly to interact with Go as the most simple way.
- As being based of `reflect` to interact with data you can easily figure out by reflect too.
- Uses little endian.

### Fixed size types
- Types from this category are of a fixed size, never going to change no matter what.
- All types are following "type name size" (as size as byte): int8 1, int16 2, int32 4, int64 8, uint8 1, uint16 2, uint32 4, uint64 8, float32 4, float64 8, complex64 8, complex128 16. (int, uint and uintptr are special cases, they must be parsed to the largest to int as int64 and uint and uintptr as uint64).
- Complex types are encoded as real part then imaginary part.

### Slices
- Slices are very common and useful in Go so it must be implemented in a great way to never fail, the first 8 bytes called "size" is the size/length of the slice (aka number of elements)
- An element will call to be encoded or decoded by its following bytes and the size(if not fixed size type)
- Strings are slices.

### Arrays
- Arrays are like slices but they include the size from initialization.

### Maps
- Maps works as slices they first have the map size then the elements.

### Interface
- `reflect.Interface` is an `any` or `interface{}` in Go (preferable the 2nd), they do not have implicit type so bin wouldn't be able to decode unless we add following the other kind which is what it does.
- `Fixed Size Types`: just includes a byte of `reflect.Kind` type.
- `Slices`: includes the `reflect.Kind` type, if array is type of `interface{}` the type byte can be `reflect.Interface` too, all followed by the normal parsing of size and elements. `[reflect.Interface reflect.Slice reflect.Interface size ...]`.
- `Arrays`: just like slice but does not have size as it is implicit when initialize it.
- `Maps`: maps are trick so you need to understand that first it comes key then value, if key is defined then just value, all followed by size and elements. `[reflect.Interface Key Value size]`.

### Unsupported
- Currently `bin` does not support only channels and functions.