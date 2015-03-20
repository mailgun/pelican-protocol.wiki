Intent of Pelican Protocol: Eliminate phishing
==================================================

Abstract: We propose a means to allow all HTTP websites to be operated securely without the cost and pain of SSL certificates.  Our protocol would also strengthen the security of SSL based websites. Adoption of these techniques would eliminating large swaths of phishing and identity theft.

According to [https://www.trustworthyinternet.org/ssl-pulse/], as of 2015 Feb 7, in a sample of over 100K of the most popular web-sites, only 16% have adequate security. SSL/TLS is based on a model whose greatest weakness is that you are forced to give up your ability to control your own security. Instead you are delegating your security to a largely unknown set of third parties that run the certificate infrastructure.

We should have security by decentralized, free, impersonation-free secure web browsing.  HTTPS certificates are vulnerable, troublesome, and cost money. Security should be free, it should be decentralized, and it should be the default. If adopted, this proposal would make that happen. We propose to achieve this end with an SSH-based protocol, called the Pelican Protocol, for all HTTP servers. It is backwards compatible with existing HTTPS deployments.

The motivating question here: how do we once and for all eliminate Phishing attacks that steal your passwords and credit cards numbers?  By going to SSH-tunneled-HTTP(s).  When browsing the web, imagine a future in which you only ever have to remember one password, ever.  As a website operator, imagine not having to waste time and money paying for and setting up TLS/SSL certificates.

Phishing is a fancy word for stealing an identity. The most egregious mechanism for this theft is server impersonation.  A computer server that pretends to be somebody else is “phishing” for a user's credentials.  Phishing is particularly harmful when impersonating a trusted web site, such as that run by a bank or Paypal or other online service that can charge our credit cards or steal our passwords.

The real solution to server impersonation is to avoid human-based judgment of what sites are real, and instead take full advantage the secure login management technology. One such technology that has been around for years is currently used to protect a user’s login to remote computers. It is called Secure Shell protocol, or SSH. This research proposes an SSH based mechanism to prevent phishing, extending to websites the protection currently enjoyed by shell login.

Why not use content analysis to detect phishing?  Consider the problem from the point of view of Mailgun, a mail delivery service. As a mail service, all we get in sender's emails are links. We cannot follow these links because they might be un-subscribe or other transaction initiation hooks, and we don’t want to unsubscribe recipients from our customers. Hence we have no reliable access to the content behind the links.  Moreover, a link can also trivially be directed through a link-shortening service, which means that link analysis and content analysis are not reliably available to us.  We have no way of easily telling if a private link-shortening service is in use.  Finally, a server can trivially tunnel a connection by MITM it to any other server they wish. Hence identification by IP address or URL is extremely weak security and easily vulnerable to the most trivial of countermeasures by unsophisticated attackers. Hence we have no reliable means to detect phishing itself until a server presents itself for login. It is at this point, once the server presents itself and requests login, that our automated detection of impersonation can start. A long-used method to accomplish this was introduced with the SSH protocol, and consists of verifying the server’s key fingerprints. The fingerprint is a one-way cryptographic hash (an HMAC really) of the server's private key. Hence a fingerprint cannot be faked (or man-in-the-middled) without access to the private key that only the server knows.


Since 1995, or "Haven’t we met somewhere before?"  TOFU based authentication
----------------------------------------------------

Wells Fargo advertises "since 1852" to emphasize continuity and long-term operation. These attributes suggest the business is worthy of trust.  The use of SSH server key fingerprints is analogous: a reputable server is the same one that we saw before (matching credentials this time), and it has been in business for a long time (we’ve visited the same sight often in the past).  This is called Trust-On-First-Use (TOFU) based security. Although imperfect, it takes us a giant step forard from TLS certificates.  When combined with TLS, it gives us belt-and-suspenders protection. We take as a given premise the idea that the first signup at a new service is authentic and has not been observed by a phishing site operator.  Phishing sites are very short lived[cite MAAWG stats] so this is a reasonable assumption.  Further, it will be hard for any small (non-government based) adversary to maintain continuous Man-in-the-middle (MITM) interception for a continuous period of time, and hence we again can rely upon comparison of previously established credentials with the currently offered credentials to verify that the server we are talking to has not been impersonated.


Human perception of computer identity based on the presentation of a webpage and an URL is a very weak and still easily fooled through any number of measures, include DNS hijacking and DNS cache poisoning. Replacing this frail check with an automatic and strong crypto-secure SSH based login mechanism for web sites will eliminate phishing completely (should everyone adopt the protocol) and also has a number of advantages that may not be immediately obvious.

It allows a single-sign-on.  Only one password ever needs to be remembered, and that password only needs to be entered once after turning on one’s computer.

From the web developer's point of view, this proposal is a huge win. Web developers would no longer need to create yet another insecure login mechanism, and access to websites will be completely automatic and transparent, never again requiring a user to enter a password, since the key verification happens automatically. Accessing a new custom web service will become as easy as changing your television to a new channel.

SSH is decentralized in administration, not requiring X.509 certificates. So it is fast to set up, and secure both HTTPS and HTTP.  We will provide prototype forward and reverse proxies that make it trivial to try the system in place. 

Upgrading incrementally from existing servers
--------------------------------------

A pelican port could be shared initially by a choice of http(s) or ssh. It could run traditional http(s) OR the SSH tunneled version.  The user and the server are authenticated when the port is used in SSH mode.  Possibly places to start prototyping this (already provided by the standard “sslh” package; plus: https://github.com/stealth/sshttp ;  https://github.com/jamescun/switcher ; https://news.ycombinator.com/item?id=8970402 ;  https://github.com/JamesDunne/sslmux ; https://github.com/yrutschle/sslh; Resources for the forward proxy include:  https://github.com/armon/go-socks5 ; https://github.com/hailiang/socks ; http://blog.matee.net/post/tor-proxy-with-go ; if the ssh keyexchange isn't anonymous enough and we need the socialist millionaire's protocol, there is always http://godoc.org/golang.org/x/crypto/otr  and  https://pond.imperialviolet.org/ and the SIGMA-I references therein.


We propose a proof of concept pair of proxies to enable seamless experimentation with this protocol.  The forward proxy provides key management services akin to the ssh-agent program, but through a nice web interface that will be universally usable by people everywhere. 

The reverse proxy operates in place of an existing webserver on ports 80 and 443, and simultaneously also accepts SSH protocol on those ports. We may write it stand alone at first, and may later integrate it into Vulcand.

Once an SSH session is established through the reverse proxy, the HTTP or HTTPS session is tunneled inside the SSH channel.   Although there is also the un-secured HTTPS channel available on the same port for backwards compatibility, should this scheme become popular enough, that un-secured protocol could be disabled, possibly completely.

Needed Extensions:  currently the establishment of a new account is not an automatic process, and we will propose/provide an automated protocol that allows users and service provides to quickly and securely establish new accounts that serve as the basis of the on-going secure relationship. On the user’s computer, this is exactly like setting up SSH public-key based login for the first time. The user generates a new public and private key pair naming them according to the identity of the server and the role the user wishes to create, contacts the server, checks the identity offered by the server (possibly against known blacklists), accepts the identity of the server, and provides the server with the public key half of the key pair.

Alerting the user: our forward proxy will offer nice key-management and single sign-on for the user. It is analagous to, and may be backed by, the ssh-agent utility that comes with the SSH tools suite.  When a phishing site asks for login, then this ask has to be announced to the user. Hence on first visit to a new site, there are two warnings to the user that this may be “Not the website you were expecting” – first, the server key will be completely unknown. Second, the server will not have knowledge of our public key, as so further suspicion can be raised. 

We should experiment with the usability of asking the users if they want to trust this website.  We may need to require login websites to adopt special markings or presentation protocol in order to accomplish the login/and or sign-up automatically.

Preservation of one’s key archive:  We should make the key archive un-lockable with a single strong passphrase (and or 2FA).  We should allow that archive to be backed-up and emailed and imported to another device (e.g. your phone) with ease.

Homograph attacks are impossible for users to visually distinguish (using unicode look-alike characters). Meaning human judgement cannot be relied on.

Centralized certificate authorities make it simple to target a big payday by hacking into one authority. In order to be able to respond quickly, everyone everywhere needs to be able to manage their own keys. Trust agility is an adjective for the alternative; meaning we can revoke trust in any authority, and we can choose which authorities to trust.

"[That whole certificate authority thing], that was a bit of a hand wave." [moxie marlinspike reports interviewing the inventor of SSL certificate authorities, Kipp Hickman of Netscape 1990s; https://www.youtube.com/watch?v=Z7Wl2FW2TcA at 16:00-17:00]


Pre-empting concerns
---------------------
what happens if I loose my site key. My cloud server got destroyed by accident, so I lost my keys.

a) Don't loose your keys. Loosing your key(s) is really bad. Do backups, regularly and automatically, and automatically test your restore protocol.

a) multiple key and key rotation protocols are provided.

b) we make it super easy to backup the keys from server and from the client, via Email

threat model
--------------

We aren't trying to stop all attacks, just those based on clicking a link in an email that
takes you to a website you "supposedly" have seen before.

