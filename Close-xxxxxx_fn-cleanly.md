xxxxxx_fn functions are executed in an independent task. They are mainly composed of a tokio::select within a loop, and manage multiple mpsc.

To close a xxxxxx_fn function from outside the function :
- drop xxxx_command_tx (that causes a None in xxxx_command-rx.next() and breaks the loop in the xxxxxx_fn function),
- loop on xxxx_event_rx until it returns None (that empties waiting events),
- await on the xxxxxx_fn spawn handle.