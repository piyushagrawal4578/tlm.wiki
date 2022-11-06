# TLM Sockets
 Socket which enables asynchronous bi-directional data transfer between the initiator and the target component. A socket is like a port or export, in fact it is derived from the same base class as ports and export. Components that initiate transactions are called initiators, and components that receive transactions sent by an initiator are called targets.  Initiators have initiator sockets and targets have target sockets. However, unlike a port or export, a socket provides both a forward and backward path.  Thus you can enable asynchronous bi-directional communication by connecting sockets together.  To enable this, a socket contains both a port and an export.      
 You cannot connect initiator sockets to other initiator sockets and you cannot connect target sockets to target sockets.  
  

* **Syntax:**  
 
              uvm_tlm_b_initiator_socket     
              uvm_tlm_b_target_socket


![hjhj drawio (2)](https://user-images.githubusercontent.com/110447788/200188742-62dda45a-548d-4a8b-a0f9-c68fff568086.png)

**Code Snippet:**























**Output Snap:**



