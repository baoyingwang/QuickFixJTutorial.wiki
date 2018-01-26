MORE DETAIL TO BE ADDED



# send and recv thread in brief
recv : network -> mina IO handler threads -> QFJ Message dispatcher thread -> single thread for all connection or each thread has its own thread

send: client pub thread(build message, and invoke session.send) -> mina IO handler thread (if block sending is configured, send within client pub thread)


# send code skeleton, which will help us to understand the send threads
```
Session::sendRaw(Message msg, num(always 0)){

    increase seq and set it to msg    
    
    send(String msgStr){
      log msgStr
      responder.send(msgStr){
         netty write(SocketSynchronousWrites=N-default or Y)
      }
    }
    
    persist the msgStr (PersistMessages=Y-default or N)
}

```

