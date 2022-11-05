# TLM Sockets

A socket is like a port or export in fact, it is derived from the same base class as ports and export. However, unlike a port or export a socket provides both a forward and backward path.  Thus you can enable asynchronous (pipelined) bi-directional communication by connecting sockets together.  To enable this, a socket contains both a port and an export.  Components that initiate transactions are called initiators, and components that receive transactions sent by an initiator are called targets.  Initiators have initiator sockets and targets have target sockets.  

 
   ![tlm-socket](https://user-images.githubusercontent.com/110447788/200114452-8e9186b7-7bc3-4d00-a334-7d86c365da7c.png)
