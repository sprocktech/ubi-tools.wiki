## Introduction
UniFi Talk is a React app written in Node.js that configures a running instance of FreeSWITCH by making API calls to it.

### Third-Party SIP Providers
In the Talk System Settings there is a way to add third-party SIP providers if you'd rather not pay for the Talk subscription. Start by giving the provider a name, then add the fields you need, most providers need at least the following:

* realm
* username
* password
* register

For a complete reference on the available fields and values, see here: [https://freeswitch.org/confluence/display/FREESWITCH/Sofia+Configuration+Files](https://freeswitch.org/confluence/display/FREESWITCH/Sofia+Configuration+Files)