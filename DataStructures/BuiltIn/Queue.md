## [Queue](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))

A Queue is a first-in, first-out (FIFO) structure. It is used by certain
algorithms which must process items in the order they were encountered.

Java's ArrayDeque can be used directly as a Queue.

- [C++ Queue](http://www.cplusplus.com/reference/queue/queue/)
- [Java ArrayDeque](http://docs.oracle.com/javase/7/docs/api/java/util/ArrayDeque.html)


Note that in C++, you must use `top()` to retrieve the item before using `pop()`
to remove it from the queue, whereas in Java, `remove()` returns the item it is
removing.

- C++: `int item = q.top; q.pop()`
- Java: `int item = q.remove();`



