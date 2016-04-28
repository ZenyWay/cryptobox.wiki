## threat model assumptions
### networks, email and unauthenticated user-agents are not trusted
### the administration server may be compromised
the administration server should not be trusted with access to unencrypted user data,
or unencrypted private keys enabling such access.
this greatly limits the value of hacking into the server since gains are limited to worthless, encrypted data.

nonetheless, the service owner should make best efforts to protect the server,
if not simply to mitigate DoS attacks (e.g. intruders can still interrupt the service, lock out users, etc.):
high security levels together with extremely limited gains greatly mitigate threats of intrusion.
the distributed nature of a couchDB application with data replication on multiple devices
intrinsically greatly limits gains, and thus mitigates threats, from ransomware or DoS attacks of the server.

### the client code, including any security updates, is reliably delivered over a secure TLS connection to the user-agent on the user's device
responsibility is shared between the service owner,
3rd parties such as app stores, certificate authorities, nameserver operators,
and the end user

this is arguably the weakest link in the entire system requiring particularly meticulous attention to security.
it includes the entire chain, from the development tools of source code contributors,
to the service and servers delivering the client code, to the end user.
* common secure open source development processes such as those
employed in the linux kernel development, can help mitigate threats from and to the development chain.
* trusted app and browser-extension stores provide mitigation of threats to the client code delivery.
* the user must not prevent delivery-chain related security updates from being reliably delivered to the user-agent

### the user's device and user-agents on that device are not compromised		
responsibility for the security of an end user's device and user-agents on that device is shared
between the end-user and 3rd parties involved in manufacturing and delivering the device hardware
and software running on the device.

the user should access cryptoboxes exclusively from trusted devices
running an up-to-date OS 'known to be secure' and follow best practices to keep the device secure.
additionally, users should be aware of risks from social engineering attacks which attempt to fool the user
into unknowingly enabling access to sensitive or security-relevant data.

no system can protect access to personal data from a compromised user device
>if a skilled attacker hacks into your device, he can steal your digital identity: credentials, personal data, etc.

in any case, it is highly recommended if possible to add Two-Factor Authentication (TFA) such as OTP
to online accounts depending on the security of cryptobox-based client applications.

## necessary but insufficient prerequisites supporting the threat model assumptions
### mitigation against common TLS threats: user-agent settings, certificate chain, nameserver, zero-day
only TLS connections 'known to be secure' should be accepted by servers.	
server-side TLS should build on nameservers 'known to be secure'
and an established certificate authority with a strong reputation.

to help mitigate against a compromised TLS connection to the administration server,
messages can be additionally encrypted and signed with openpgp,
where most critical for security.
to this effect, a signed server certificate is delivered to the user-agent:
* the private key of the server certificate should remain secret to the administration server.
* the server certificate should be renewed on a regular basis.
* the certificate signing key should be managed independently from the administration server
and its public counterpart should be embedded in the client code,
i.e. delivered from the trusted client code delivery chain.

### the couchDB database and its administration service should run on a dedicated secure server		

### the client code should be delivered from a trusted, separate, dedicated secure server		
e.g. from trusted app or browser extension stores	
[Service Workers](http://www.html5rocks.com/en/tutorials/service-worker/introduction)
might also provide a reliable means of delivering client code to user agents
on a first-time-trust basis, similar to the browser app store trust model.

in any case, users should be warned about the risk of running software downloaded from a server,
in particular when the software is downloaded with every access to the server.