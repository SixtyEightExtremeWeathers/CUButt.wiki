Vibrations from each source are divided into **threads**. A thread is a queue of vibration intensities, where each value represents 100 ms of vibration.

Each thread can be configured independently in the mod's settings menu, and each thread also has its own **priority**. The priority can be any `float` value.

Every 100 ms, the first element is taken from each thread. The threads are then progressively filtered out until only one remains:

1. Among threads with the same priority, only the thread with the highest intensity value remains.
2. All threads whose priority has the same **integer part** are mathematically added together into a single thread.
3. After that, only the thread with the highest priority remains.

For example, suppose you have thread A with a priority of `0`, thread B with a priority of `0`, and thread C with a priority of `0.5`. If all three are vibrating simultaneously, the resulting vibration will be:

`max(A, B) + C`

If a thread with a priority of `1` or more is added, it will override all the other threads.

This is why the `death` thread in the mod has a priority of `100`: all other threads should be overridden when the character dies.
