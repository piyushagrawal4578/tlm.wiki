# TLM Sockets
 Socket which enables asynchronous bi-directional data transfer between the initiator and the target component. A socket is like a port or export, in fact it is derived from the same base class as ports and export. Components that initiate transactions are called initiators, and components that receive transactions sent by an initiator are called targets.  Initiators have initiator sockets and targets have target sockets. However, unlike a port or export, a socket provides both a forward and backward path.  Thus you can enable asynchronous bi-directional communication by connecting sockets together.  To enable this, a socket contains both a port and an export.      
 You cannot connect initiator sockets to other initiator sockets and you cannot connect target sockets to target sockets.  
  

* **Syntax:**  
 
              uvm_tlm_b_initiator_socket     
              uvm_tlm_b_target_socket


![hjhj drawio (2)](https://user-images.githubusercontent.com/110447788/200188742-62dda45a-548d-4a8b-a0f9-c68fff568086.png)



**Code Snippet:**      

                  class initiator extends uvm_component;

                 `uvm_component_utils(initiator)

                  uvm_tlm_time delay;
                  seq_item req;

                  // Declare a blocking initiator socket
                  uvm_tlm_b_initiator_socket #(seq_item) socket_i;

                  function new(string name = "initiator", uvm_component parent = null);
                  super.new(name, parent);
                  endfunction

                  function void build_phase(uvm_phase phase);
                  super.build_phase(phase);
                  //Create an instance of the socket
                  socket_i = new("socket_i", this);
                  delay = new("delay");
                  endfunction

                  task run_phase(uvm_phase phase);
                  super.run_phase(phase);
                  repeat(2) begin
                  req = seq_item::type_id::create("req");
                  assert(req.randomize());
                  `uvm_info(get_name(), $sformatf("Send req =\n%0s", req.sprint() ), UVM_NONE);
                  // Use the socket to sent data
                  socket_i.b_transport(req,delay);
                  end
                  endtask
                  endclass


                 class target extends uvm_component;
                 `uvm_component_utils(target)

                 // Declare a blocking target socket
                 uvm_tlm_b_target_socket #(target, seq_item) socket_t;

                 function new(string name = "target", uvm_component parent = null);
                  super.new(name, parent);
                //Create an instance of the target socket
                 socket_t = new("socket_t", this);
                 endfunction

                virtual task b_transport(seq_item req, uvm_tlm_time tlm_delay);
               `uvm_info(get_type_name(), $sformatf("Received payload =\n%s", req.sprint()), UVM_NONE);
                endtask
                endclass



In this example, we are using tlm sockets which enable the bidirectional data transfer between the initiator and target component. Here, we are creating a seq_item class by extending the uvm_sequence_item class which is already present in the object class. Using `uvm_object_utils we are registering our "seq_item" class. Then, create the constructor [function new()]for the class "seq_item".


















**Output Snap:**


**GitHub code link:**

**GitHub log file link:**
