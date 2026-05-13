# Thread Starvation & Async/Await Scalability Lab

## 1. Purpose
This experiment demonstrates the impact of **Thread Starvation** in a web server environment. By limiting the available worker threads, we compare the performance and resilience of synchronous (blocking) operations versus asynchronous (non-blocking) operations.

## 2. Experimental Setup
- **Framework:** ASP.NET Core Minimal API.
- **Resource Constraints:** The `ThreadPool` is strictly limited to **2 worker threads** to simulate a high-load scenario on limited hardware.
- **Latency Simulation:** Both endpoints simulate a 5-second database I/O delay.
- **Testing Tool:** Apache Benchmark (`ab`).

### Endpoint Implementations
- `/sync-db`: Uses `Thread.Sleep(5000)` which blocks the executing thread.
- `/async-db`: Uses `await Task.Delay(5000)` which releases the thread back to the pool during the wait.

## 3. Results Analysis
![Sync vs Async Results](./ThreadTestDemo/images/benchmark.png)
### Case A: Synchronous Blocking (`/sync-db`)
- **Command:** `ab -n 500 -c 100 http://localhost:5191/sync-db`
- **Result:** **FAILED**. 
- **Observation:** The server crashed after only 40 requests. Since all available threads (2) were blocked, the OS backlog queue filled up, leading to connection resets. This is a classic case of Thread Starvation.

### Case B: Asynchronous Non-blocking (`/async-db`)
- **Command:** `ab -n 500 -c 100 http://localhost:5191/async-db`
- **Result:** **SUCCESSFUL** (500/500 requests completed).
- **Throughput:** ~16.56 requests/second.
- **Observation:** Despite having only 2 threads, the server remained responsive and handled 100 concurrent users effectively. The `async` mechanism allowed threads to be reused, preventing the server from being overwhelmed.

## 4. Conclusion
Asynchronous programming is not about making a single task faster; it's about **improving the system's capacity to handle more tasks simultaneously**. In modern web development, using `async/await` for I/O-bound tasks is essential to maintain high availability and prevent server crashes under load.