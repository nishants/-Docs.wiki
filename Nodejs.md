**Node.js** is an open source, cross-platform runtime environment for server-side and networking applications


### Threading
Node.js **operates on a single thread**,
hence no cost of context-switching between threads. 
The design goal of a Node.js application is that **any function performing I/O must use a callback.**
The design of sharing a single-thread between all the requests means it can be used to build highly concurrent applications. 
**Doesn't allow scaling with the number of CPU cores** of the machine it is running on.