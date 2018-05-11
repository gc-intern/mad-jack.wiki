Logging is a key component of the Safe House project. This page will outline the steps to log smart device communication for use in the ELK stack. 

## Domoticz Data Push
Through its JSON API, Domoticz supports notification of device state. An HTTP listener was established to take data sent from Domoticz and parse the information into Logstash, which can then be indexed into Elasticsearch.

### Build and run Domoticz Web Listenr

### Configure Domoticz Notifications
