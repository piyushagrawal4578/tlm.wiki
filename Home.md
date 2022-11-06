# TLM Sockets
 socket which enables asynchronous bi-directional data transfer between the initiator and the target component. A socket is like a port or export, in fact it is derived from the same base class as ports and export. Components that initiate transactions are called initiators, and components that receive transactions sent by an initiator are called targets.  Initiators have initiator sockets and targets have target sockets. However, unlike a port or export, a socket provides both a forward and backward path.  Thus you can enable asynchronous bi-directional communication by connecting sockets together.  To enable this, a socket contains both a port and an export.      
 You cannot connect initiator sockets to other initiator sockets and you cannot connect target sockets to target sockets.  
  
![hjhj drawio (1)](https://user-images.githubusercontent.com/110447788/200118153-7c7c5ab0-c123-4c61-ada9-00c79a01fcc3.png)

