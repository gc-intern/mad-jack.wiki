Logging is a key component of the Safe House project. This page will outline the steps to log smart device communication for use in the ELK stack. Although most of the devices

## Domoticz Data Push
Through its JSON API, Domoticz supports notification of device state. An HTTP listener was established to take data sent from Domoticz and parse the information into Logstash, which can then be indexed into Elasticsearch.

### Build and run Domoticz Web Listener

### Configure Domoticz Notifications

## IFTTT
To enable notifications to the ELK stack, you will need to make use of the IFTTT.com web service.
### Account Connection
1. Register for a free account at IFTTT.com
2. On the web UI, click **Services** and search for Smart Life. You will be prompted to enter your Smart Life credentials to connect your Smart Life account to IFTTT.

### IFTTT to Domoticz
