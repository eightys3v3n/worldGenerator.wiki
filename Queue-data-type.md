A Queue is a sort of "wrapper" for the c++ queue data type. It makes the standard queue data type thread safe by locking modifications to the queue before making new modifications.

the following member functions wait to lock the queue when they start and unlock the queue when finished as well as notify any threads monitoring modifications to the queue.
- void push(TYPE) | adds a new element to the back of the queue.
- void pop() | removes the first element in the queue.
- TYPE front() | returns the first element in the queue.
- TYPE first() | returns the first element in the queue, then removes the first element all.
- void clear() | removes all elements from the queue.

the following member functions do special stuff.
- unsigned int size() | returns the size of the queue without locking it.
- void untilSize(unsigned int s) | locks the queue, then waits for it's size to be s. it wakes and checks the size when the queue is modified.
- bool empty() | returns true if empty, false if not empty, without locking the queue.
- void lock() | waits to lock the queue, then saves the id of the current thread; does NOT unlock the queue when finished. this is used to stop any thread except the current one from modifying the queue.
- bool unlock() | unlocks the queue for other threads. returns false if the queue is not locked, or if it was successfully unlocked, returns true if this thread doesn't own the lock.
