
# How to

It is straight forward just configure based on the manual
https://www.quickfixj.org/usermanual/2.0.0//usage/secure_communications.html

Of course, you have to be familiar with java SSL basic, refer below
* https://github.com/baoyingwang/JVM_TroubleShooting/wiki/Java-SSL
* https://github.com/baoyingwang/LibrariesEvaluation/wiki/Tool-%3A-Stunnel-as-SSL-relay


# Appendix - another FIX engine - Cameron FIX Engine SSL setup
```
<Party
      compid="FIXUAT"
      trustStore="SSLCertificates/truststore.jks" trustStorePassword="your pwd"
      keyStore="SSLCertificates/keystore.jks"  keyStorePassword="your pwd" keyPassword="your pwd"
     needClientAuth="true">
```


