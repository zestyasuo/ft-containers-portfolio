# ft_containers

Custom C++98 implementations of several STL-style containers, written as a School 21 / 42 systems programming project.

The goal of the project is to rebuild the core behavior of familiar standard containers from scratch: memory management through allocators, iterator categories, reverse iterators, relational operators, SFINAE-based overload selection, and behavior checks against the real STL.

## Implemented Containers

| Container | Header | Notes |
| --- | --- | --- |
| `ft::vector` | `inc/vector.hpp` | Dynamic array with random-access iterators, capacity management, element access, modifiers, and relational operators. |
| `ft::map` | `inc/map.hpp` | Associative key-value container backed by a custom binary search tree. |
| `ft::stack` | `inc/stack.hpp` | Container adaptor with the standard stack interface and relational operators. |

Supporting components:

- `ft::pair`, `ft::make_pair`, `ft::enable_if`, `ft::is_integral`
- `ft::iterator_traits`, custom iterator tags, distance helper
- `ft::random_access_iterator`
- `ft::reverse_iterator`
- tree iterators for `map`
- `ft::lexicographical_compare` and `ft::equal`

## Why This Project Matters

This repository is not a wrapper around STL containers. The interesting part is the low-level work normally hidden behind the standard library:

- allocating raw storage and constructing objects manually
- preserving value semantics through constructors, assignment, and destructors
- implementing iterator behavior compatible with STL algorithms
- distinguishing iterator-range overloads from fill overloads in C++98
- comparing custom containers against `std::vector`, `std::map`, and `std::stack`

It is a compact project, but it touches many of the ideas that make C++ containers difficult: ownership, invalidation, type traits, const-correct iteration, and exception boundaries.

## Build

Requirements:

- `clang++` or another C++ compiler with C++98 support
- `make`

Build the demo binary and the comparison test suite:

```sh
make
```

Run the demo and all tests:

```sh
make run
```

Clean generated files:

```sh
make clean
make fclean
make re
```

The project is compiled with:

```sh
-Wall -Wextra -Werror -std=c++98
```

## Testing

The test suite builds a `tests` executable and compares `ft` containers with their STL equivalents across constructors, iterators, capacity methods, element access, modifiers, observers, operations, and non-member overloads.

Run only the test suite:

```sh
./tests
```

Detailed comparison logs are generated under:

```text
tester/
```

Example successful output:

```text
VECTORS :
Constructors : [OK][OK][OK][OK][OK][OK][OK]
Assign : [OK]
Iterator : [OK][OK][OK][OK][OK][OK][OK][OK]

MAP :
Constructors : [OK][OK][OK][OK]
Operations : [OK]...

STACK :
Member functions : [OK][OK][OK][OK][OK][OK][OK][OK][OK]
```

## Example

```cpp
#include "inc/vector.hpp"
#include "inc/map.hpp"
#include "inc/stack.hpp"

int main()
{
    ft::vector<int> numbers;
    numbers.push_back(21);
    numbers.push_back(42);

    ft::map<int, const char *> labels;
    labels[21] = "school";
    labels[42] = "answer";

    ft::stack<int, ft::vector<int> > stack(numbers);
    stack.push(84);

    return labels.begin()->first + stack.top();
}
```

Compile a small example with:

```sh
clang++ -Wall -Wextra -Werror -std=c++98 -Iinc example.cpp
```

## Project Structure

```text
.
|-- inc/
|   |-- algorithm.hpp
|   |-- binary_search_tree.hpp
|   |-- map.hpp
|   |-- random_access_iterator.hpp
|   |-- reverse_iterator.hpp
|   |-- stack.hpp
|   |-- tree_iterator.hpp
|   |-- utils.hpp
|   `-- vector.hpp
|-- src/
|   |-- main.cpp
|   |-- tester.cpp
|   |-- tester_main.cpp
|   |-- tester_map.cpp
|   |-- tester_stack.cpp
|   `-- tester_vector.cpp
`-- Makefile
```

## Implementation Notes

`ft::vector` stores elements in allocator-managed contiguous memory and grows its capacity as elements are inserted.

`ft::stack` is implemented as a container adaptor, so it can work with a custom underlying container such as `ft::vector`.

`ft::map` uses an unbalanced binary search tree with a sentinel for end iterators. Tree depth depends on insertion order, so lookup can take linear time in the worst case.

## Status

A clean source build passed on macOS arm64 with Apple Clang. The included
`./tests` comparisons reported `[OK]` for `vector`, `map`, and `stack`.
