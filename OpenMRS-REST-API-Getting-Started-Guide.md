The docu

-   The documentation for the usage of the OpenMRS REST API can be found on [this](https://wiki.openmrs.org/display/docs/REST+Web+Services+API+For+Clients) Confluence page.
-   Also see [GSoC with OpenMRS - Improved REST API Documentation Demo - YouTube](https://www.youtube.com/watch?v=pXPswYgx1DY)

The authentification is being done with basic auth.

# Usage examples

## Bash

### How to query the details of an existing patient?<a id="sec-2-1-1" name="sec-2-1-1"></a>

    curl -u admin:Admin123 "http://165.227.147.18:8080/openmrs/ws/rest/v1/patient/07d93059-9957-44d9-bdc9-829232377d60"

### How to find a patient by identifier?

    curl -u admin:Admin123 "http://165.227.147.18:8080/openmrs/ws/rest/v1/patient?identifier=John"

    curl -u admin:test "http://${SERVER_IP}:${SERVER_PORT}/openmrs-standalone/ws/rest/v1/patient?identifier=John"

## AngularJS

-   <https://github.com/openmrs/openmrs-contrib-uicommons#openmrs-rest-module>
-   [AngularJS and REST - #omrs15 tutorial](https://www.slideshare.net/sunbiz/angularjs-and-rest-omrs15-tutorial)

## Android

-   [GitHub - openmrs/openmrs-contrib-android-client: Android client for OpenMRS](https://github.com/openmrs/openmrs-contrib-android-client)
-   [openmrs-contrib-android-client/RestApi.java at master · openmrs/openmrs-contrib-android-client · GitHub](https://github.com/openmrs/openmrs-contrib-android-client/blob/master/openmrs-client/src/main/java/org/openmrs/mobile/api/RestApi.java)

## Java

-   Example request with authentification: [How do I create a patient using the REST API? - Ask OpenMRS - OpenMRS Talk](https://talk.openmrs.org/t/how-do-i-create-a-patient-using-the-rest-api/2439/5)
-   <https://github.com/openmrs/openmrs-module-webservices.rest#example-client-code>
-   [bahmni-gauge/BahmniRestClient.java at master · Bahmni/bahmni-gauge](https://github.com/Bahmni/bahmni-gauge/blob/master/bahmni-gauge-commons/src/main/java/org/bahmni/gauge/rest/BahmniRestClient.java)
-   <http://svn.openmrs.org/openmrs-contrib/examples/webservices/hackyswingexample/src/main/java/org/openmrs/test/wsclient/RestClient.java>

# Extensions

-   [GitHub - openmrs/openmrs-module-webservices.rest: Provides RESTful web services for OpenMRS](https://github.com/openmrs/openmrs-module-webservices.rest)
-   [Bahmni/openmrs-module-idgen-webservices: Rest services for openmrs idgen api](https://github.com/Bahmni/openmrs-module-idgen-webservices)

