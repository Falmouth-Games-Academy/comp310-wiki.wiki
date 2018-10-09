# Stack

## The Basics of the Stack

Within computer science the stack is an abstract data type [[1]](https://en.wikipedia.org/wiki/Stack_(abstract_data_type)), which allows for data to be stored in the order it was added and then removed in the same order. A very common way to explain the stack is to look at it as if it were a stack of plates, with plates being added on top of each other and preventing any previous plates being removed out of order.

The use of the stack can vary though it's commonly used for functions like backtracking through steps in a program or undoing certain actions if the user made a mistake. This isn't the only use for the stack with it's particular kind of storage being used for efficiency [[2]](https://en.wikipedia.org/wiki/All_nearest_smaller_values) and memory management .


## The 6502 and Stacks

The 6502 implements an descending Stack, starting at $FF and growing downward as data is added into the array. The 6502 is also referred to as an empty stack, which simply means the stack pointer is pointing to an empty space in the array. Once a value has been added the stack then points to the next available slot. It's worth noting that it's good practice to reset your stack pointer to $FF when calling reset to prevent overflowing the stack. [[3]](https://wiki.nesdev.com/w/index.php/Stack)

[[4]](https://upload.wikimedia.org/wikipedia/commons/b/b4/Lifo_stack.png)![Stack Image ](https://upload.wikimedia.org/wikipedia/commons/b/b4/Lifo_stack.png)

## References
* [1]https://en.wikipedia.org/wiki/Stack_(abstract_data_type)
* [2]https://en.wikipedia.org/wiki/All_nearest_smaller_values
* [3]https://wiki.nesdev.com/w/index.php/Stack
* [4]https://upload.wikimedia.org/wikipedia/commons/b/b4/Lifo_stack.png