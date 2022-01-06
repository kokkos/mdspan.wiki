ISO-C++ standard proposals are not the best tutorials for how to use their proposed features.  This is intentional—there's enough content to be written in exploring the technical design issues that a tutorial-style introduction is out of place in such documents.  However, it also means that proposals such as [P0009](https://wg21.link/P0009) for `mdspan` reach a level of maturity where they are ready for production implementation and use, but without a single tutorial-style introduction.  Here's an attempt to do so for `mdspan`.

What is `mdspan`?
=================

In its simplest form, `std::mdspan`[<sup>1</sup>] is a straightforward extension of `std::span` to enable multidimensional arrays.
Using CDAT you can create them from a pointer to the underlying data, and its extents:

```c++
int* data = /* ... */

// View data as contiguous memory representing 4 ints
auto s = std::span(data,4);

// View data as contiguous memory representing 2 rows
// of 2 ints each
auto ms = std::mdspan(data,2,2);
```

Accessing the data then happens via its `[]` operator (note the `mdspan` implementation in this repository uses the `()` if the compiler doesn't
support multi argument `[]` - a feature which was voted into C++23).

```c++
for(size_t i=0; i<ms.extent(0); i++)
  for(size_t j=0; j<ms.extent(1); j++)
    ms[i, j] = i*1000 + j;
```

`std::span` is in C++20, and introductions to it can be found all over the internet.  Thus, this tutorial assumes basic familiarity with `std::span`.

Extents
---------------

Just like `span`, you can use both dynamic extents and static extents with `mdspan`.
Unlike `span`, `mdspan` is not directly template on individual extents, but packs all of them into an explicit `extents` object.

```c++
// Create an extents objects with one runtime dimension and one static extent.
std::extents<std::dynamic_extent,4> exts(3);
```

You can construct an `mdspan` by providing the individual extents to the constructor (either all of them, or just the dynamic ones),
or handing in an `extents` object. 

```c++
int* data = /* ... */
int size = /* ... */

auto s = std::span<int, std::dynamic_extent>(data, size);

int rows = /* ... */
constexpr int cols = 4;
using ext_t = std::extents<std::dynamic_extent, cols>;
auto ms =
  std::mdspan<int, ext_t>(data, rows);
```

Note that there is a convenient alias for `extents` with all `dynamic_extent`.
```c++
static_assert<std::is_same_v<std::dextents<2>,
   std::extents<std::dynamic_extent, std::dynamic_extent>>;
```c++

// existing practice with existing library features:
template <class T>
using my_pool_alloc_vector = std::vector<T, my_pool_allocator<T>>;

// similar use with mdspan:
template <class T>
using dyn_span_2d = std::mdspan<T, std::dextents<2>>;
using particle_positions_view = 
  std::mdspan<double, std::extents<std::dynamic_extent, 3>>;
```

We will, obviously, continue to use the canonical form in this document, but keep in mind that the verbosity of actual code in your domain may have significantly less verbosity.  It is also possible that some helper alias templates will be added to the standard in the future, but the committee will probably wait one cycle at least to see what developes as common practice.

Construction
------------

As alluded to above, in its simplest form `mdspan` is constructed just like `span`, but with more sizes.  The simplest form of the constructor takes a pointer (`T*` for `mdspan<T, ...>`) and a variadic pack of dynamic sizes:

```c++
template <class... Integer>
constexpr explicit
mdspan(pointer ptr, Integer... sizes);
```

The pointer represents the start of the data, and the sizes represent the extents of each of the dynamic dimensions, or all dimensions.  The simplest form of `mdspan` is also default constructible, copyable, movable, assignable, and so on in a manner exactly analogous to `span`.

Layout and access customization
-------------------------------

The design of `mdspan` addresses a *much* broader variety of needs than `span`. In many scenarios, it even makes more sense to use a *one*-dimensional `mdspan` instead of a `span`. 
This broader scope of use cases is addressed through two customization points: *LayoutPolicy* and *Accessor*.

```c++
template <
  class T,
  class Extents,
  class LayoutPolicy=std::layout_right,
  class Accessor=std::accessor_basic
>
class mdspan;
```

These two customization points define the data layout (i.e., turning a bunch of indices into an offset) and data access (e.g., turning a pointer and an offset into a reference) respectively.  You can think of these customizations like the same kind of thing as the `Hash` template parameter on `std::unordered_map` or the `Allocator` template parameter on `std::vector`.  These are things that most of the time you don't have to touch, and that most algorithms shouldn't have to care about—how many times have you written a function that takes a `std::vector` and had to write a different version of the function for different allocators? (Probably not that often, if ever.)

A more advanced tutorial will cover the topics of layout and access customization, but for now, it's sufficient to know that two simple ones are provided: `std::layout_right` and `std::layout_left`, with the right-most and left-most indices are fast-running, respectively.  When discussing matrices, these are often described as C-style layout (or row-major) and Fortran-style (or column-major), respectively.

# Footnotes

##### <sup>1</sup> We'll use the namespace `std` in this document, since that is eventually where `mdspan` will end up, but as is the case with all implementations of standards proposals, the actual implementation is in namespace `std::experimental` until the proposal is accepted.  It's a common convention among users of these features to put `namespace stdex = std::experimental` somewhere in their project to reduce verbosity.  
[<sup>1</sup>]:#note-1
