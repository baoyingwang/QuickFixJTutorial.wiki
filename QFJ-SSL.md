STATUS - UNDER CONSTRUCTION

Cameron FIX Engine SSL setup
```
<Party
      compid="FIXUAT"
      trustStore="SSLCertificates/truststore.jks" trustStorePassword="your pwd"
      keyStore="SSLCertificates/keystore.jks"  keyStorePassword="your pwd" keyPassword="your pwd"
     needClientAuth="true">
```

Refer: 
* https://github.com/baoyingwang/JVM_TroubleShooting/wiki/Java-SSL
* https://github.com/baoyingwang/LibrariesEvaluation/wiki/Tool-%3A-Stunnel-as-SSL-relay