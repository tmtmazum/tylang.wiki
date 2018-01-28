## Overview of Features
### Supported Types
### Functions

### Classes
Example mathematical vector class:
```c++
import(math)

vec2i = class
{
public:
  magnitude = @() -> { math.sqroot(x*x + y*y) }

private:
  m_x = int{0}
  m_y = int{0}
}

mat4x4i = class
{
public:
  multiply: @(x:int) -> int{..}  // forward-declaration

private:
  m_data = int*4*4{0}
}
```

### Limited Feature-sets
To ease development we will divide the larger feature-set of the language into smaller more manageable chunks, to allow us to incrementally add more features.

TYLANG 0.1
----------
- Supported Types: int
- Auto-deduced Variables `e.g. x = {2}, y = int{4}, z = {2.add(1)}`
- Single-line functions with a single parameter `e.g. foo = @(a) -> { a.add({1}) }`
- Single-line procedures with a single parameter `e.g. pr = @(a) { stdio::putchar(a) }`
- Comment lines using //
- Supported standard library functions: putchar(), getchar(), int.add

TYLANG 0.2
----------
TBD
