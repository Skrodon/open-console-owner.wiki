 Distributed networks are beautiful

Internet is large, really, really large.  Still, some companies seem to be able to control major parts of it.  People with a sense of independence and privacy are afraid that those companies develop uncontested monopolies and limit our freedoms.  And yes, there are many examples that (sometimes forced by governments, sometimes commercial gains, sometimes simply incompetence) our personal space gets violated.

One way to avoid companies and governments to get too much to say about our personal space, is to refuse to use any kind of centralized systems.  Instead, design open protocols and distribute open software, which anyone can use by themselves to use to connect to everyone else over internet.  These "open" agreements have been very successful in the past: ISO standards, RFCs by IETF, W3C (and by many more organizations) have published standards for everyone to use.  These standards made internet as we know it: mainly an organic system.  But that's not only positive.

Internet is mainly build on open standards, and even most commercial software is mainly build on open software.  But not everything is free and open.  For instance, (commercial) organizations manage parts of DNS at cost. Network traffic needs cables and switches from commercial providers.  Websites need a hosting location in a data-center.

Although you can run a totally independent DNS (Tor's Onion), private cables (via dark fibers), and website hosting at home, it is for most tasks very convenient to have some party which organizes those needs efficiently for you. However, this comes with the danger that those parties become too hard to compete with: that they dominate internet.

# Distributed or Centralized?

The discussion about distributed versus centralized solutions is confusing. It is easy to mix-up layers of technologies and abstractions. It's subjective what "too much power" is, and how bad "central guidance" is.  Let's throw in another term: (un)coordinated.

For instance: DNS uses a beautifully distributed network of servers: free to add your own.  It scales like nothing else, and is sincerely redundant.  All protocols are open, with many competing implementations.  On the other hand, you cannot add your own top-level domains, and are bound to local monopolies to register a name under a "public suffix".  Governments require you to prove your personal identity, to get a DNS name.  This is organizationally at least a partially distributed, centrally organized activity: DNS does live without its monopolizing coordination at the top level.

Transmitting bytes over physical connections is also ruled by many, many standards.  Like IPv4 and IPv6, for different transmission speeds, VLANs, you name it. Here, the driving forces are: better compatibility and performance.  Network equipment suppliers have a selling-point in being better in networking than their competitors. There is no (need for?) institution which coordinates the progress.  As long as everything is compatible with IPv4, we will stick with it.  On the other hand, where the hardware is really free to evolve, it needs IP-addresses which are under a really strict regime.  Totally unfree to make your own choices.

Another example: internet time.  Many applications will start behaving horrible when the servers do not synchronize their timestamps.  In this case, the solution can be perfectly distributed: everyone can add physical clocks to the network or synchronize on clocks of neighbors.  There is only little central coordination about leap seconds, but the natural central coordination is the universe.  Close to ideal free from monopolies.

What we can learn from these three examples, is that internet has many close to uncoordinated features, but also strongly managed areas.  Coordination is not always the result of poor design of protocols: there are legal, technical, or traditional reasons for it to exists.  And sometimes, you would really like

# Can we use it?

Application of the huge diversity of protocols, rules, and processes require knowledge and training.  More and more, professionals get specialized in narrow areas of the whole "internet".  A much larger audience is technical enough to be able to use tools to build websites and web-apps without understanding the details.  The majority of the population is able to use websites to order a book or to submit their tax.  These are big achievements: many complex technologies working together to serve normal people.

Now, over time, more and more complex services are offered to "normal" people.  People have to take steps which are challenging, like proving their identity with legal quality.  People need to use wallets to remember the passwords they use.  People need to prove domain ownership, to start a mastodon account.  How can you expect people to keep track for which service they have registered, how they identified themselves, where they signed-up for?

It's not only a growing problem for the average internet user to manage the contacts with services, it is also a problem for the service providers.  Let say, because of European law, you need to restrict the user of a service to a domain that the person owns.  The user is permitted to request a take-down on a search engine, but only for his own website.  As implementer of the take-down procedure, in which way will you let the user proof that ownership?  There are at least 6 different ways available, and it depends on circumstances which way some user can achieve.  Should each service provider implement this again?  Can you explain this to "the average" internet user?  Do internet users like to go through this procedure, for every service they want to contact to?

Concluding: although the "proof ownership of your website" has good technical solutions, the variety of solutions, the complexity of the application, and the frequency people may need to go through it, make normal internet users despair.  Without ignoring the imminent danger of monopolization, coordinating applications can bring users and services together in a way that the average person will be able to make its work, and services can apply it with minimal effort.

# What does Open Console offer?

In large abstraction, Open Console is an identity provider.  Where the existing identity providers focus on personal identities, Open Console adds "identity by proof".  Where popular identity providers, like Google ("login by Google", OpenID) can give you access to a service based on your personal information configured in Google, will Open Console extend this with "login by proving you own a website".

Connecting to an internet service has two sides: the user needs to deliver some facts about his identity (name, email address, bank account), the service provider needs to verify and authorize that identity (sign terms and conditions, present license).  In the current internet, both sides have to put effort in this over and over again.  Open Console simplifies this enormously: taking away the repetitive part of this process.

The "average internet user", gets to choose which way it can provide a proof for the ownership of a website to Open Console.  The "average service provider" can trust Open Console that it performed the verification, so does not need to implement those algorithms itself.

To list the simplifications that Open Console bring:
  - the users get proof once, use many;
  - the services get trusted proofs without effort;
  - the user and services remember each other (contracts);
  - the user can organize its relations to internet services; and
  - very visual which user data is shared with the service provider.

# Decentralized?

If this new infrastructure would not be coordinated, then users and/or service providers would still need to take the same actions on multiple systems.  Although possible, it will end-up in the same mess as OpenID has become: everyone wants to become an OpenID provider, to attract customers, but nearly no-one wants to accept IDs from other sources, for the same commercial reason.  This can be avoided by a strong, fully open initiative: the best defense against a commercial monopoly, is an early open and free option.

Distributed, uncoordinated internet use is really beautiful, until it makes internet unusable for the average internet user.  When the chaos is too large, central organizing facilities improve the usability and acceptance of complex technologies.



