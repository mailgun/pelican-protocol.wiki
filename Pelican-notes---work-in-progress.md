stream multiplexing libraries in golang
----------------

https://github.com/glycerine/yamux

https://github.com/glycerine/muxado

Avoiding downgrade attacks
-----------------------------
How can we avoid downgrade attacks, where the mitm just interferes with traffic just long enough to get the two parties to degrade to HTTP instead of SSH? sites that do both http and https have this problem.

* you need backwards compatibility; but once (the first time) a site has been contacted over SSH, it needs to be impossible to backwards after that: you insist upon ssh based communication from then on. That would indicate an attack in progress. Really the user just needs to be able to know if the site is being run over an ssh tunnel or not; and in a way that is hard from MITM/bad websites to fake.

* The proxy can interpose a brief page with stats saying how many times... could be faked, but if we include the person's name and site/identity browsing history, which the server cannot know, that could be fairly convincing that the "how many times" data comes from the proxy and not from the server side.


human factors and usability
------------------------------
a. primary audience is developers and web admins, since they would have to run the reverse proxy in front of their web sites to begin with.

b. usability for sysadmins: how to rotate and backup keys.

c. usability for web-browser users: how to move keys and known hosts around, how to back them up.

d. usability for web-browser users: we shouldn't mask the fact that there is a password and login, because otherwise the user won't know that they are logged in. If we secure their http traffic, how will they know they can have more trust in a site? The user won't know that they've been identified if it is just at the protocol level.

e. New style of Single Sign On: Opt-in with 2FA. Make this super easy for developers to add on to their website.

f. The 2FA could be the real selling point for sysadmins/devs: the user knows that they have logged in because they get the text message request to the enter confirmation code. This also neatly solves the "notify the user" issue.

more on the weakness of https
-----------------------------------
https://www.grc.com/fingerprints.htm

http://en.wikipedia.org/wiki/CRIME 

client anonymity
----------------------
In case we are being MITM-ed, we don't want to tell the server who we are at first.
Can the server detect if its a "new account key" and change its credentials? Yes.



New account creation can be MITM if we use well-known private hostkey keys
--------------------------------------------
So: we cannot ask servers installing pelsh to re-use a well known key as a host key.
Instead: they must generate their own, unique server-host keys. It is the account
keys for pelican_newacct that can/must be shared widely.


Is HTTP an insurmountable weakness?
-----------------------------------

if you have already been Man-in-the-middled, so every communication comes from somebody you don't know, and they can easily pretend to be anybody else, can you break out of the ball?  Can you break out of your own Truman show bubble?

You can easily detect and prevent MITM interference if you already know the server's fingerprints, because then communication has to come from the private key that the server owns.

So how can we make it computationally expensive to MITM every connection?  
a) build sleep into the protocol
b) require 2factor authentication over cell phone

even better: force the MITM to provide useful computational resources, such as being an edge cache?

speed of light issues: many times MITM will slow things down compared to straightpath, so timing could be used to detect mitm presence.

It turns out HTTP is actually easier to prototype of SSH, so this is in our favor.

Make the argument: setting up anti-phishing protection needs to be zero-cost. Because it does. Look at how often self-signed certs are used(!)

-----------

from http://perspectives-project.org/
>The Certificate Authority model have long been criticized as a potential security risk, and recent incidents demonstrate that the security concerns are not just theoretical:
>
>May 2011: Indications point to the Syrian government actively performing man-in-the-middle attacks (More Info)[https://www.eff.org/deeplinks/2011/05/syrian-man-middle-against-facebook]
>March 2011: Certificate Authority is hacked, leading to the issuing of fraudulent certificates for sites including google.com, yahoo.com and msn.com (More Info)[https://www.eff.org/deeplinks/2011/03/iranian-hackers-obtain-fraudulent-https]

Tofu
----
trust on first use. From the perspectives paper [https://perspectivessecurity.files.wordpress.com/2011/07/perspectives_usenix08.pdf]

obvious counter measure: introduce a second channel, that has not been compromised. e.g. cell phone.

To reduce vulnerability of the Trust on first use (Tofu)
---------------------------
We need to make a really big deal out of the first use -- i.e. here is where we need 2 factor auth, email verification, 

Twilio for sms?

how locked down can sshd be?
----------------
We can restrict -L forwarding
http://superuser.com/questions/516417/how-to-restrict-ssh-port-forwarding-without-denying-it

However we cannot (apparently) restrict -R reverse forwarding. This would make it easy to do a Denial-Of-Service attack on the sshd server. i.e. A user can exhaust a server's socket table by doing alot of -R socket setups.

Implication: do we need to use the golang sshd implementation to void opening a ton of security holes?

Important technique is to use `command=` in the `authorized_keys` file, e.g.
http://wiki.hands.com//howto/passphraseless-ssh/


essentials of the new-account-creation protocol
=============

Client obtains
---------------
* server's public key, for future TOFU based prevention of MITM attack.

Server obtains
---------------
* client's public key, and from this the derived account name

highly desirable
------------------
let people (developers) interact with a normal ssh client, and obtain new server public keys, account name, and provide new account RSA-4096 bit public keys.

essentials of the secure-browsing-over-ssh protocol
=====================================================

client
------------
opens ssh-client connection to server using clients public key and the derived account name, and forwards over that channel a tunneled stream that the server will point at the webserver (e.g. on server port 80).

the client is acting a socks-proxy and passes requests to that website over the secured channel.

server
---------------
receives and validates the client's login over pub/priv keys, forwards a secured channel to servers own port 80.

implementation considerations
=================================

Why not re-use the existing sshd/ssh clients directly?
--------------------------------------------------------
its really hard to lock down the sshd because it has so many options [e.g. apparently it is impossible to allow -L but not -R reverse forwards?? reference: http://superuser.com/questions/229743/howto-disable-ssh-local-port-forwarding ; the AllowTcpForwarding option is all or nothing]; plus it must be run as root and is written in C. The go implementation offers the ability to lock down the server much more, run in a chroot jailed and not as root, and generally shrink the surface area for attack by alot. Web services don't need root and actual user accounts on the machine is not a scalable design for alot (say 100M) users.

Implementation examples of SSH server in golang
--------------------------------------
http://www.reddit.com/r/golang/comments/2p1cms/high_interaction_ssh_honeypot/

https://github.com/glycerine/sshForShits

https://github.com/theojulienne/gitpacklib

https://github.com/kdorland/ssh_chat

https://github.com/buth/stocker

https://github.com/shykes/dssh

https://github.com/bruston/x/blob/master/brutelog/server.go

https://github.com/dutchcoders/sshproxy

https://github.com/mikespook/sts

https://github.com/marpie/noSSH  <- another honeypot

https://github.com/Kane-Sendgrid/wormhole  <- does connection forwarding

https://github.com/duncankl/ssh-mars <- GPL website login/mars example

https://github.com/progrium/duplex

https://github.com/sdboyer/gitrd/blob/master/sshd/sshd.go  # server key fingerprint / sshd example

https://github.com/Scalingo/go-ssh-examples

https://github.com/benjojo/dos_ssh

Riskiest issues/most important to validate
----------------------

What is the user experience when a MITM/phishing attack occurs?

a) alert if: First time at a site; do you want to create a presence on this site (run away, this should not be our first login!; give nothing;  give email; give more).

b) alert if: server key has changed. A MITM attack may be in progress.  Choices: go back to safety; accept the new key once; accept the new key permanently but retain old key (to allow future detection of reversion to old key and thus evidence of previous attack); delete old key and only keep new key.

c) alert if: our credentials do not appear to provide access to the information we expect.

How do we securely create a new account?

In order to avoid MITM/phishing during account creation, we require the server to provide a standard account "bootstrap_sshttps" that utilizes a well known public/private key pair for the bootstrap account. This allows the establishment of the secure tunnel and allow the storage and verification of the server key fingerprint.

Once logged in via the bootstrap account, there are goals for the server and goals for the client.

a) goals for the server: obtain a validated email, possibly from a human who passed a captcha test, and to associate that email with a public key. Optionally: possibly obtain validated credit card info.

b) goals for the client: to establish a unique account on the server that is associated 1-1 with my email, and to provide the server with my new public key in a way that cannot be tampered with by a man-in-the-middle.

To accomplish this goal, we proceed in two stages:

Stage 0: Setup an account with mailgun to send validation emails.

Stage 1: The goal here in stage 1 is to allow the server to be stateless (as possible) until receiving a validated email that is associated with a public key.

  a) accept an email, an SMS-phone number, and a public key from the client. There's no point in not having a 2nd factor (the SMS message) from an outside channel to verify account status at this point.

  b) validate the address before sending, and then send an verification email to the provided address.
  The verification email should contain a fixed length nonce encrypted with the servers private key and then with the clients public key. 

  c) In addition the email may also optionally contain a captcha challenge to be solved.

  d) send validation code to the phone number over SMS as well.


[design point here:] we could allow further subsequent validation rounds here. For example, if a credit card is going to be required, we could require entry of that info, plus force waiting until user verifies possession of the account by micro-charge ammounts. TODO: consider where best to incorporate Credit Card (CC) verification into the signup process.

In stage 2, the client is returning after having received the validation email

  a) (optionally require) credit card information here, to further validate the account. Only services which plan to bill for an account would require this. Todo: this may be too early to require CC, or it may be too late in terms of detecting fraudulent credit cards. See discussion above too.

  b) but always: accept from the client the decoded challenge (encrypted nonce), which should confirm association of email with public key and verified SMS. Accept from client the solution to the Captcha if not already validated.  Also accept from client at this point (Prefix, First, Middle, Last, Suffix Name) so that a full name of a person can be associated with the account.


Q: How does the user recover lost login credentials or move them to a new host?
A: one click to email yourself a password protected bundle.



Concerns about the prototype
--------------

Q: What if we are behind a firewall that really checks for SSL traffic and not SSH traffic?

A: This would not be an issue if the protocol is widely adopted. Such firewalls would have to be relaxed; this is easily done without any security compromise.
In the meantime, https://github.com/yrutschle/sslh suggests that proxytunnel or corkscrew can be used.

---

Q: Will the proxy-ing result in lost information in the server logs about the actual client IPs?

A: In the fast/cheap prototype, yes. It is possible to preserve the original endpoint information, using 'Linux IP_TRANSPARENT and some netfilter trickery'. An example:

from http://blog.stalkr.net/2012/02/sshhttps-multiplexing-with-sshttp.html
and https://github.com/stealth/sshttp

>SSH/HTTP(S) multiplexing with sshttp
>Sebastian Krahmer (@steaIth, c-skills) made and released a nice SSH/HTTP(S) multiplexer: sshttp. Such a program is needed when you want to share your HTTP (or HTTPS) port with SSH to be able to use SSH when behind a network that only allows outbound connections to HTTP (or HTTPS) and does not bother to do protocol inspection. Learn more by reading the readme.
>
>I was previously using sslh but sshttp has a killer feature: it uses Linux IP_TRANSPARENT feature with netfilter trickery (marking + specific routing table) to pass the original IP to destination (sshd or httpd) which means your logs still show original IP (and not 127.0.0.1). Since it's a great program, not necessarily easy to set up (not yet? packaged), in this post I'm sharing my setup.

----

Q: What if Quantum computers suddenly make RSA PKI obsolete?

A: Then sshd will get upgraded to a non-vulnerable setup (e.g. http://en.wikipedia.org/wiki/Post-quantum_cryptography ), and we'll just re-use that work like everyone else will.
