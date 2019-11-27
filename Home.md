# OCARIoT Account Microservice API

This is the service responsible for generating and managing the credentials of OCARIoT users. The account service defines permissions for users with different roles in the OCARIoT platform and generates access tokens that shall be used for accessing the OCARIoT resources.

### Getting started

This documentation describes all possible responses for all routes available on this service, with different response types and errors separated by feature.

Visit [auth](https://github.com/ocariot/account/wiki/POST-Auth) to understand a little about the authentication mechanism and how to use it.

### Query string support

GET ALL routes support the use of query strings, and use this [middleware](https://github.com/nutes-uepb/query-strings-parser/wiki) to transform them into a format recognized by MongoDB (database used in this microservice), MySQL, and other databases.
