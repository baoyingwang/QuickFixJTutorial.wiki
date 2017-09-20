TODO: JDBCStoreFactory(maybe put it as HA part)

Introduction
For the storing,QFJ will store outgoing message to some place. For FIX session, the outgoing messages are required on sequence gap.

note: whethere incoming messages are stored? Maybe no. I haven't found incoming messages with the files of FileStoreFactory output.  But it needs double check for other factory, e.g. JDBCStoreFactory.

Where:
Controlled by StoreFactory + related configuration properties. StoreFactory is required when you setup QFJ Initiator and Acceptor.
It support
file :  FileStoreFactory
jdbc: JDBCStoreFactory

Store or not
   PersistMessages=Y(default). or N

Storage Rollover for FileStoreFactory
Not required, since the filestore files will be cleaned on each session reset.
it is ok for the cleaning on each session reset, since the messages are printed via LogFactory.
for TCM, it will save history store files.  

note: for JDBCStoreFactory, it is saved in database. You could manually arhive history messages in database accordingly.

What: only ouging messages.
    Had quick quick check on the store files. Looks like it does not save incoming messages. Only outgoing messages in the body file. The outgoing messages are useful for sequence number gap.

Implementation Detail
It is straight forward for the source code level. You can find FileStoreFactory from the tutorial source code, e.g. begin.FirstQFJClient.


Implementation Details
It is straight forward to setup a StoreFactory. You can find how to setup FileStoreFactory in begin.FirstQFJClient, and other examples.
Just new a java reference. It will load the configurations. So, you need be familar with related configuration entries, to control it.

Related parameters
PersistMessages	If set to N, no messages will be persisted. This will force QFJ to always send GapFills instead of resending messages. Use this if you know you never want to resend a message. Useful for market data streams.	Y
N	Y
Pasted from: http://www.quickfixj.org/quickfixj/usermanual/1.5.0/usage/configuration.html


FileStoreFactory - saved in file
FileStorePath	Directory to store sequence number and message files. Only used with FileStoreFactory.	valid directory for storing files, must have write access	 
FileStoreMaxCachedMsgs	Maximum number of message index entries to cache in memory.	Integer. A zero will not cache any entries.	Integer.MAX_VALUE



Reference
http://www.quickfixj.org/quickfixj/usermanual/1.5.0/usage/configuration.html
