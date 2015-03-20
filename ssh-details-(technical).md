
Diffie-Hellman key exchange
-----------------------------
Diffie-Hellman produces a shared secret that neither side could have derived alone. 
The server then encrypts that secret with the server's private key; this is called the server's host-key. Upon receipt of the host-key cyphertext, the client decrypts that cyphertext with the server's public key, and recovering the shared secret, knows then that the server with who we are communicating knows the private key.

notes on ssh
----------------

http://security.stackexchange.com/questions/1599/what-is-the-difference-between-ssl-vs-ssh-which-is-more-secure


> From a strict cryptographic point of view, they both provide authenticated encryption, but in two different ways.

>SSH uses the so-called Encrypt-and-MAC, that is the ciphered message is juxtaposed to a message authentication code (MAC) of the clear message to add integrity. This is not proven to be always fully secure (even if in practical cases it should be enough).

> SSL uses MAC-then-Encrypt: a MAC is juxtaposed to the clear text, then they are both encrypted. This is not the best either, as with some block cipher modes parts of the MAC can be guessable and reveal something on the cipher. This led to vulnerabilities in TLS 1.0 (BEAST attack).

> So they have both potential theoretical weaknesses. The strongest method is Encrypt-then-MAC (add a MAC of the ciphered message), which is implemented, e.g., in IPsec ESP.

> SSH's binary packet protocol is encrypt-and-MAC where for every plaintext message (m) it sends the ciphertext E(m)++MAC(m) (concatenate encrypted message with MAC), versus SSL which does E(m++MAC(m)). However, SSH is much more than just its binary packet protocol (key management, remote shell client/server, does file transfer, etc), while SSL (now called TLS) is just the transport layer protocol that is used in other protocols that add in the necessary functionality (e.g., HTTPS, FTPS, IMAPS etc.). Also see comparison of EtM, E&M, MtE at: crypto.stackexchange.com/questions/202 –  dr jimbob May 9 '13 at 16:39
  	 	
> Fully agreed, there is much more than what I wrote; that's what I meant with my incipit "from a strict cryptographic point of view". –  Halberdier May 9 '13 at 20:55


claim: ssh session keys are ephemeral, and so provide perfect forward security
-----
> The Diffie–Hellman key exchange protocol can offer PFS if it generates a new key (by using a new set of parameters) for every session. This is the default behavior, and the great majority of implementations use ephemeral parameters, but for clarity it is common to refer to this behavior as "ephemeral Diffie–Hellman" (EDH or DHE), just to be on the safe side. PGP-style encryption, as it was noted above, does not offer PFS. But SSH does, since SSH session keys are ephemeral and are exchanged between hosts using DHE. [from: http://lwn.net/Articles/572926/]

claim: ssh prevents MITM attacks
------
> Fingerprints are something that cannot be duplicated. A fingerprint (otherwise known as an HMAC) is a hash of the secret key. The secret key is never transmitted, but calculated independently by both the client and the server using the preshsared master key. In PKI, the private and public key are useful because a) the private key cannot be derived from the public key and b) the public key can be used to encrypt data that can be decrypted with the servers private key, and vice versa. Therefore, without knowing the servers private key, you can never perform a useful MITM attack on an SSH session. Plus, most times SSH will simply resume a session rather than negotiate a new one. This involves sending the session ID in plain text, but resuming encryption with the pre-determined cypher suite, which is unknown to the attacker, or [M], in this scenario. [http://security.stackexchange.com/questions/67242/does-public-key-auth-in-ssh-prevent-most-mitm-attacks ]

http://www.gremwell.com/ssh-mitm-public-key-authentication

claim: password-based-ssh is insufficient to prevent MITM
-----
http://www.gremwell.com/ssh-mitm-public-key-authentication

>
>SSH is a protocol for secure remote login and other secure network services over insecure networks. To detect man-in-the-middle attacks SSH clients are supposed to check the host key of the server, for example by comparing it with a known good key. Should the client neglect to check the server key (or an attacker manage to steal the private key of the server) the connection becomes vulnerable to active man-in-the-middle attacks, according to RFC 4251, The Secure Shell (SSH) Protocol Architecture (section 4.1) and other resources.
>
>The above statement is indeed true for password-based authentication. There are some tools implementing the attack, for example MITM-SSH. However, there are no tools implementing MITM against an SSH connection authenticated using public-key method (this feature is in TODO list of the above mentioned tool though). Being pressed to produce a PoC for this attack, I have attempted to implement it only to discover it is quite impossible and here is why.
>
>During SSH connection setup the peers use Diffie-Hellman to generate encryption keys and a session ID. We assume that MITM attacker has already managed to circumvent the server host key validation and tricked the peers into establishing the connection. Effectively, there are two connections: first between the client and the attacker, and second between the attacker and the server. In case of password authentication the game is over: the attacker can see the password sent by the client, relay it to the server, and basically do whatever he or she wants.
>
>The things are a bit more complicated in case of the public key authentication method. The client uses its private key to generate a signature and submits the signature to the server. RFC 4252, The Secure Shell (SSH) Authentication Protocol (section 7) tells us exactly how the signature is generated:
>
>   To perform actual authentication, the client MAY then send a
>   signature generated using the private key. ... The signature is sent
>   using the following packet:
>
>      byte      SSH_MSG_USERAUTH_REQUEST
>      string    user name
>      string    service name
>      string    "publickey"
>      boolean   TRUE
>      string    public key algorithm name
>      string    public key to be used for authentication
>      string    signature
>
>   The value of 'signature' is a signature by the corresponding private
>   key over the following data, in the following order:
>
>      string    session identifier
>      byte      SSH_MSG_USERAUTH_REQUEST
>      string    user name
>      string    service name
>      string    "publickey"
>      boolean   TRUE
>      string    public key algorithm name
>      string    public key to be used for authentication
>
>Now the attacker has a problem, as the client and the server have different ideas about what session identifier is supposed to be. Obviously, the server will reject the signature supplied by the client and public-key authentication will fail.
>
>The session identifier is calculated based on (among other things) the shared secret negotiated by the peers using Diffie-Hellman algorithm. The algorithm itself does not protect against active MITM attack, but it makes it impossible for MITM attacker to influence the choice of the shared key (and by extension the session ID) by the victims.
>
>So public-key authentication has somewhat unexpected side effect of preventing MITM. Nice to know.

reference: the ssh RFC discussion of MITM prevention
-----
http://tools.ietf.org/html/rfc4251#section-9.3.4

> 9.3.4.  Man-in-the-middle
> 
>    This protocol makes no assumptions or provisions for an
>    infrastructure or means for distributing the public keys of hosts.
>    It is expected that this protocol will sometimes be used without
>    first verifying the association between the server host key and the
>    server host name.  Such usage is vulnerable to man-in-the-middle
>    attacks.  This section describes this and encourages administrators
>    and users to understand the importance of verifying this association
>    before any session is initiated.
> 
>    There are three cases of man-in-the-middle attacks to consider.  The
>    first is where an attacker places a device between the client and the
>    server before the session is initiated.  In this case, the attack
>    device is trying to mimic the legitimate server and will offer its
>    public key to the client when the client initiates a session.  If it
>    were to offer the public key of the server, then it would not be able
>    to decrypt or sign the transmissions between the legitimate server
>    and the client unless it also had access to the private key of the
>    host.  The attack device will also, simultaneously to this, initiate
>    a session to the legitimate server, masquerading itself as the
>    client.  If the public key of the server had been securely
>    distributed to the client prior to that session initiation, the key
>    offered to the client by the attack device will not match the key
>    stored on the client.  In that case, the user SHOULD be given a
>    warning that the offered host key does not match the host key cached
>    on the client.  As described in Section 4.1, the user may be free to
>    accept the new key and continue the session.  It is RECOMMENDED that
>    the warning provide sufficient information to the user of the client
>    device so the user may make an informed decision.  If the user
>    chooses to continue the session with the stored public key of the
>    server (not the public key offered at the start of the session), then
>    the session-specific data between the attacker and server will be
>    different between the client-to-attacker session and the attacker-
>    to-server sessions due to the randomness discussed above.  From this,
>    the attacker will not be able to make this attack work since the
>    attacker will not be able to correctly sign packets containing this
>    session-specific data from the server, since he does not have the
>    private key of that server.
> 
>    The second case that should be considered is similar to the first
>    case in that it also happens at the time of connection, but this case
>    points out the need for the secure distribution of server public
>    keys.  If the server public keys are not securely distributed, then
>    the client cannot know if it is talking to the intended server.  An
>    attacker may use social engineering techniques to pass off server
>    keys to unsuspecting users and may then place a man-in-the-middle
>    attack device between the legitimate server and the clients.  If this
>    is allowed to happen, then the clients will form client-to-attacker
>    sessions, and the attacker will form attacker-to-server sessions and
>    will be able to monitor and manipulate all of the traffic between the
>    clients and the legitimate servers.  Server administrators are
>    encouraged to make host key fingerprints available for checking by
>    some means whose security does not rely on the integrity of the
>    actual host keys.  Possible mechanisms are discussed in Section 4.1
>    and may also include secured Web pages, physical pieces of paper,
>    etc.  Implementers SHOULD provide recommendations on how best to do
>    this with their implementation.  Because the protocol is extensible,
>    future extensions to the protocol may provide better mechanisms for
>    dealing with the need to know the server's host key before
>    connecting.  For example, making the host key fingerprint available
>    through a secure DNS lookup, or using Kerberos ([RFC4120]) over
>    GSS-API ([RFC1964]) during key exchange to authenticate the server
>    are possibilities.
> 
>    In the third man-in-the-middle case, attackers may attempt to
>    manipulate packets in transit between peers after the session has
>    been established.  As described in Section 9.3.3, a successful attack
>    of this nature is very improbable.  As in Section 9.3.3, this
>    reasoning does assume that the MAC is secure and that it is
>    infeasible to construct inputs to a MAC algorithm to give a known
>    output.  This is discussed in much greater detail in Section 6 of
>    [RFC2104].  If the MAC algorithm has a vulnerability or is weak
>    enough, then the attacker may be able to specify certain inputs to
>    yield a known MAC.  With that, they may be able to alter the contents
>    of a packet in transit.  Alternatively, the attacker may be able to
>    exploit the algorithm vulnerability or weakness to find the shared
>    secret by reviewing the MACs from captured packets.  In either of
>    those cases, an attacker could construct a packet or packets that
>    could be inserted into an SSH stream.  To prevent this, implementers
>    are encouraged to utilize commonly accepted MAC algorithms, and
>    administrators are encouraged to watch current literature and
>    discussions of cryptography to ensure that they are not using a MAC
>    algorithm that has a recently found vulnerability or weakness.
> 
>    In summary, the use of this protocol without a reliable association
>    of the binding between a host and its host keys is inherently
>    insecure and is NOT RECOMMENDED.  However, it may be necessary in
>    non-security-critical environments, and will still provide protection
>    against passive attacks.  Implementers of protocols and applications
>    running on top of this protocol should keep this possibility in mind.

discussion: server-keys change(?) because aws-assigned ip address changes
-----------------
http://security.stackexchange.com/questions/39990/is-it-safe-to-disable-ssh-host-key-checking-if-key-based-authentication-is-used
