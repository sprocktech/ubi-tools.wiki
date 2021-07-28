## Introduction
UniFi Talk is a React app written in Node.js that configures a running instance of FreeSWITCH (FS) by making API calls to it.

### Third-Party SIP Providers
In the Talk System Settings there is a way to add third-party SIP providers if you'd rather not pay for the Talk subscription. Start by giving the provider a name, then add the fields you need, most providers need at least the following:

* realm
* username
* password
* register

For a complete reference on the available fields and values, see here: [https://freeswitch.org/confluence/display/FREESWITCH/Sofia+Configuration+Files](https://freeswitch.org/confluence/display/FREESWITCH/Sofia+Configuration+Files)

After configuring the fields, you'll need to add your DID numbers using the +E.164 format without any spaces. Even though spaces appear in the numbers displayed in the GUI after entering them, if you add spaces to the numbers yourself then FS won't be able to route incoming calls. This applies to numbers entered individually or imported from a TXT file.

Finally, add your SIP provider's IP addresses to the ACL list. This is not doing anything with the UniFi Network firewall, this is only adding the IP addresses to an allow list in the internal FS config. You'll still want to allow the IP addresses and appropriate ports in your firewall config.