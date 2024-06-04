# Distributed networks are beautiful

Internet is large, really, really large.  Still, some companies seem to be able to control large parts of it.  People with a sense of independence and privacy are afraid that those companies develop monopolies and limit our freedoms.  And yes, there are many examples that (sometimes forced by governments, sometimes commercial gains, sometimes simply incompetence) our personal space gets violated.

One way to avoid that companies and governments get too much to say about our personal space, is to refuse to use any kind of centralized coordination.  Instead, design open protocols and distribute open software, which anyone can use by themselves to use connect over internet.  These "open" practices have been very successful in the past: ISO standards, RFCs by IETF, W3C (and by many more organizations) have published standards for everyone to use.  These made internet as we know it.

# Infrastructure is the backbone

Internet is mainly build on open standards, and even commercial software is mainly build on open software.  But not everything is free and open.  For instance, (commercial) organizations manage DNS at cost. Network traffic needs cables and switches.  Websites need a hosting location.

Although you can run a totally independent DNS (Tor's Onion), private cables (via dark fibers), and website hosting at home, it is for most tasks very convenient to have some party which organizes those efficiently for you. However, this comes with the danger that those parties become too hard to compete with: that they dominate internet.

# Distributed or Centralized?

The discussion about distributed versus centralized solutions is confusing, because it is easy to mix-up layers of technologies and abstractions. Let's throw in another term: (un)coordinated.

For instance: DNS uses a beautifully distributed network of servers: free to add your own.  It scales like nothing else and is sincerely redundant.  All protocols are open, with many competing implementations.  On the other hand, you cannot add your own top-level domains, and are bound to local monopolies to get a name under a "public suffix".  This is organizationally at least a partially centralized activity, because DNS cannot live without coordination.

Transmitting packages over a line is also ruled by many, many standards.  Like IPv4 and IPv6, for different transmission speeds, VLANs, you name it. Here, the driving force is: compatibility.  Network equipment suppliers have a selling-point in being better in the network than their competitors, by performance and compatibility. But there is no (need for?) institution which coordinates the progress.  As long as everything is compatible with IPv4, we will stick with it.

Another example: internet time.  Many applications will start behaving horrible when the servers do not synchronize their timestamps.  In this case, the solution can be perfectly distributed: everyone can add physical clocks to the network or synchronize on clocks of neighbors.  There is only little central coordination about leap seconds, but the natural central coordination is the universe.

