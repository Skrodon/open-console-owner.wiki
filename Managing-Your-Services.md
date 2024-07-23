# Positioning

[2024-07-22] In the early days of WWW, people visited hand-made websites.  The websites were statically offering text and images.  Later, websites required people to register to get information, or even pay for the information presented.  The evolving technologies made it possible to offer more and more personalized smart behavior by websites: dynamic content.  The progressed up to the point were website can do everything what desktop applications can do: they now often run full service.

There are a few ways to organize the web-based applications (services like internet banking, web-shops, travel information):
1. take everything from one supplier, like Google or Office365: one login, your personal facts are distributed over all services;
2. write location and login information of all the applications you need in a notebook (as both of my parents invented) or wiki (as I do myself);
3. use apps on your phone, for each Service a separate app, the phone gives a kind-of overview.

A few organizers exist: bookmarks in your browser, wallets for password, pieces of papers.  But the whole process managing the applications you want to access, is very ad-hoc.  The easiest path is: pick one of the monopolies which integrate all services.  The "Open" (Source) space, does not accept BigTech solutions, and has currently no alternative solution (not a single global OpenID provider).  Open Console fills this gap: it helps people ("Users") to administer their relation to website-based applications ("Services").  It helps Services, to easily and openly collect facts about their  Users without reinventing the authentication wheel.

# The simple picture

In the current practice, the "User" establishes a direct relation with a "Service".  The Service offers a registration page, a login page, an email address validation process, an account configuration page with personal data, a reset procedure, and so on.  The Service makes many choices creating this process: which personal data does it want to collect, how does is validate the email-address, how does it present "Terms & Conditions", and how it changes the License.  The User also has to decide: use your work email-address or your personal address, do you want to provide all these personal facts, where will I keep my login/password, and so on.

Open Console takes parts from the effort to maintain the relation between User and Service: it professionalizes the relationship between User and Service by behaving as a Trusted Third Party (TTP) to create a "Contract".  The process of maintaining this relation gets much easier for both the User as the Service.

![20240722-user-oc-service](https://github.com/user-attachments/assets/47df3444-4111-4741-80d3-a8d757d7cdca)

In above picture, (1) represents the relation between the User and the Service it wants to use. The current situation is that both User and Service have to establish and maintain their relationship themselves.  With Open Console, the Service gets a lot of help from Open Console (2): it gets the authentication methods and User facts for free.  Open Console works as [[OAuth2|https://oauth.net/2/]] plus a far extended concept like [[OpenID Connect|https://openid.net]] towards the Service.  Open Console offers the User overview and reuse (3): a proof of email address, personal information, and the location of Services becomes really easy to administer.  It also adds trust to the Service, which has to proof itself as well.

# Open Console as the Mediator

Open Console helps both the User as the Service (providers):
* The User can make any number of abstract Identities, which represent different roles the person plays in life.  For instance, as employee, as board member of an association, or a project member.  Data which relate to it, does not need to be re-entered for difference Services;
* The User collects proofs, like ownership of an email-address, some website, or a domain-name.  These proofs are re-used between Services which require them;
* The User very explicitly sees the (personal) data which the Service provider receives.  The Service provider SHOULD not store those facts.  The agreement leads to a "Contract", where logging-in is only a part of;
* Contracts can be shared between a group of Users: the department which maintains a website, the Association Board which shares a mailing list;
* The Services do not need to implement user registration, the configuration of additional User fact, and the proof mechanisms themselves, which simplifies their processes enormously.
* Services can notify the User when needed, in a way the User prefers.

The User (or Group) and a Service establish a Contract, where they mutually agree on what information is offered to be allowed access to the Service.  Open Console makes it easy to establish and manage these Contracts.  To effectuate a Contract, the Service offers a "Login via Open Console" button --just like the "Log-in via Google/Facebook/B2Access" buttons you see now-- but OC offers much more control than these simple OpenID providers.

# Additions to current Authentication systems

Above diagram does not differ from existing authentication systems, like [[KeyCloack|https://www.keycloak.org]] or Google/Facebook Connect, but Open Console plays a crucially different game.  Just a few of the advantages:
* KeyCloack authenticates for applications within one (legal) infrastructure: you still need to register to different systems for different environments. Open Console connects you to anyone in one set-up;
* Open Console puts much more weight on access rights by ownership proofs, than by personal identities.  More and more Services require some kind of proof to function. For example, a proof of ownership of a website to register a Mastodon server.  This is pretty complex to implement for Services and to use for the User.  Open Console makes it really simple for a Service to ask for these extra trust facts;
* the use of Contracts produces a clear agreement about exchanged facts: you know exactly which facts (your private details and proofs) you share. Clicking "Login" means "effectuate the Contract", which is an abstraction level higher than an (OpenID) login;
* the introduction of the concept of Contract into the authentication process, opened the way to group owned Contracts.  For instance, manage the use of a Service with a group of colleagues without sharing passwords.

# Further reading
Be aware that this page only scratches the surface of the project. Quite a number of components have never been done before, and require standardization and new interface specifications.  To read more details, you could start with:

* Open Console, the main [[Project Overview Website|https://open-console.eu]]
* Open Console "Owner" website [[Code|https://github.com/Skrodon/open-console-owner]], [[Design/Explain|https://github.com/Skrodon/open-console-owner/wiki]], [[Demo site|https://demo.open-console.eu]]
* Open Console Connect [[Design|https://github.com/Skrodon/open-console-connect/wiki]] of extended "OpenID" facilities
* Open Console Tasks proof collector [[Code|https://github.com/Skrodon/open-console-tasks]], [[Details|https://github.com/Skrodon/open-console-connect/wiki]]
* First Service implementation: Login for OpenWebSearch.EU [[OWLer Crawler Personal Dashboard|https://dashboard.ows.eu/myowler/details/uni-passau.de]] login
* Second Service implementation: Lethe shared Take-Down request processing [[Design|https://github.com/Skrodon/Lethe/wiki/]]