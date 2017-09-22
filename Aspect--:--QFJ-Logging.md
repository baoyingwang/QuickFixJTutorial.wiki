Introduction
During QFJ run, it will print many logs.

note: Logging and Store are different aspects.
Logging is the logging of processing.
Store is the storing of incoming/outgoing messages.

Where:
Controlled by LogFactory(in your source code) + related configuration properties
It support
* screen/console: ScreenLogFactory
* SJFL delegator: SL4JLogFactory  - recommended, since it support rolling over natively by configuration(e.g. via log4j2.xml) http://quickfix-j.364392.n2.nabble.com/rolling-log-files-td7579313.html
* File directly: FileLogFactory - not recommended. It does not support rolling over(until 1.6.0 at least)
* Others: ...

Implementation Detail - SLFJLogFactory
* add related libs to classpath
apache-log4j-extras-1.1.jar
commons-io-2.5.jar (?)
log4j-core-2.6.2.jar
log4j-api-2.6.2.jar  
log4j-sl4j-impl-2.6.2.jar
slf4j-api-1.6.4jar

* setup related log4j2.xml
see log4j2 manual

* setup SLFJLogFactory, during Initiator and Acceptor

Refer:begin.FirstQFJClient, and begin.FirstQFJServer alreasy use SLFJLogFactory.

