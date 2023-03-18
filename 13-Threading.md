With the addition of version 1.2.0, LinaVG supports threading in the sense of separate databuffers for each thread. Here are some remarks about that:

**Threading is only supported if you are implementing your own custom backend. The example OpenGL backend do not care about threads. Calls to LinaVG from multiple threads using the example OpenGL backend will likely result in data races and worse.**

- LinaVG Threading Support do not make LinaVG multi-threaded, but it allows the users to call global LinaVG functions from different threads.
- If you do not care about threading, you can use all the LinaVG functions as is.
- If you do care, pass the maximum number of threads to the call to `LinaVG::StartFrame(int threadCount)` function. This will resize the internal buffers if necessary.
- All the `DrawXXX(...drawparams)` functions now have `DrawXXX(threadID, ...drawParams)` versions. You can let LinaVG know which thread you are calling these functions from.
- You should note that "threadID" in this case can not be any unique identifier, it needs to be in the range of [0, threadCount).
- Calling `LinaVG::Render(threadID)` will cause LinaVG to flush all buffers from that ID into your own custom backend's DrawXXX functions.
- Now you can implement your own concurrent rendering routine, making sure that you use separate buffers/commandlists for separate thread IDs.