_This is a brain dump of some thoughts I had on an alias system. I discussed the core of this idea on a community slack a couple of years ago, but it was never fleshed out because Nanode aliases and the Canoe alias proposal happened. More recently OpenCAP has become a great option. A wallet can support multiple alias systems of course._

# AKA

- "Also known as"

AKA is a proposal for an open source, community-driven service that associate email, Twitter, FB, GH and other well-known services to Nano accounts, and possibly other crypto currency accounts in the future. 

With a strong fuzzy search feature and integrations in wallets to grab profile images and names, I think this could provide a great user experience. As a bonus, it's quite easy to implement.

I realize that a centralized service like this is controversial, but I do think there are significant advantages to being able to
send and receive from "social network accounts". The social media giants already deal with name squatting and other issues, so
this would be a pure mapping/query service. Who knows, it could potentially encourage deeper integrations by platforms if Nano takes off.

# HOW TO REGISTER

You can associate multiple nano_ addresses with multiple social network and email addresses. In other words, there's a many-to-many relationship. Rationale later.

**This is pretty similar to how KeyBase makes you prove ownership.**

Registration could work something like this:

**E-mail**: Go to aka.io and add your email. Add an optional account description. Then pay X Nano from the address you want to associate with the email. Finally, click on the confirmation link in the email.

**Twitter**: Go to aka.io and add your Twitter handle. Add an optional account description. Then pay X Nano from the address you want to associate with Twitter.
You will get a DM from "akabot". Reply with "ok". At least conceptually, NanoTipBot could do this too - it's already out there.

**Github**: Go to aka.io and add your github username. Add an optional account description. Then pay X Nano from the address you want to associate with Github.
Create a repository with the same name as your nano_ address (or something less stupid)


etc, etc, etc

# REGISTERING BY PAYING

When registering, I propose requiring something like $0.5 worth of Nano when registering.

If we don't want the funding aspect, we can just ask for something like 1 raw.

Why ask for something like 50 cents?

Three-fold: 
1. To discourage registration spam
2. To pay for the service/staffing cost, and 
3. To help the dev fund/Nano Center and possibly a payment processor if that part is outsourced.

A transparency report would be provided twice a year or so. This would show clearly how much goes to operations. The rest should go
to the dev fund/The Nano Center/payment processor.

For staffing, I would personally like this to be **100% community operated** (initially just on people's spare time) They could be compensated per point 2, but wouldn't get rich from this :)

Maybe the Nano Center could be tasked with "hiring"? Initially, two people should be enough (not one, in case of bus accidents!)

# USING

In a wallet supporting AKA, users can search for emails and social media handles. A good wallet should display name and profile images. It should also automatically show this information in place of the nano address when there's a known alias, maybe with the nano address below the name.

I see no reason why a wallet can't support both OpenCAP and AKA at the same time. It would collate the result.

# WHY MANY-TO-MANY?

People and businesses often have more than one bank account for various purposes. Also, maybe Nano some day gets a privacy feature, which is relevant for this.

Basically you can add multiple Nano accounts to a single e-mail for instance. When searching for "someone@somewhere.com", you may thus
get multiple results. If the user registered the account with a description, then this description is displayed along with the account
when searching. Otherwise it's just the account.

# UPTIME CONSIDERATIONS

A Nano node is needed for registration of new aliases (to pick up payments to prove account ownership), but it's not used for querying.
If the node goes down, normal wallet operations are not affected, only registration of new mappings. The alternative is to outsource this to a payment processor.

This approach doesn't depend on any sort of social media API, except maybe during registration. So if Twitter or GMail is down, AKA still works for querying.

The API relies on querying an "aliasmap" table. This is an extremely simple table, but we do want to allow wildcard searching.
It should be easy to add replication and failover.

# SCHEMA

Something like this? It's important that the schema is tight so as much as possible fits in cache.

```
id: a sequence or guid
realm: int (1=nano, may support others in the future)
alias: string ("something@gmail.com" or "BillGates")
account: string ("nano_...")
type: int (1=email, 2=twitter, etc)
description: string (optional)
```

Everything is public information, so there's nothing to encrypt here.

# API

POST /api/v1/query

```json
{"alias": "bill*"}
```

Returns up to 50 matches:

```json
[
	{"alias": "BillGates", "account": "nano_...", "type": "twitter"},
	{"alias": "billy@gmail.com", "account": "nano_...", "type": "email"}
]
```

Example with a many-to-many mapping. I guess billy runs an Antique store on the side but didn't want multiple email addresses.

```json
[
	{"alias": "BillGates", "account": "nano_...", "type": "twitter"},
	{"alias": "billy@gmail.com", "account": "nano_...", "type": "email", "description": "Antique store payment"}
	{"alias": "billy@gmail.com", "account": "nano_...", "type": "email", "description": "Misc"}
]
```

That's the whole API :D We can add put/delete functionality to allow registration/removal to happen from wallets, but I think initially it's nice to have a read-only API to reduce the attack surface. Registration/deregistration can happen on aka.io initially.

Even with an read-only API, it may make sense to require wallets/services to use api keys. That way the alias queries can be throttled if necessary.

# Alias format

It's username@service

The UX is that people start typing and the wallet does live queries. Maybe it consults a local cache first, that depends on wallet. Most of the time, the service part doesn't come into play, except to display it for completeness.

For email, it's just the actual email address, with full domain as the service. I don't think it's confusing to use emails here, the context is looking up by email, not sending email.

For twitter, it's username@twitter

For github, it's username@github

For facebook, it's username@facebook

For platform X, it's going to be username@X

This way we can deal with different people having the same username on different social platforms.

UX wise, the _service_ part is toned down visually, but eligible. 

I think this spells out nicely. "Send 1 Nano to somethingsomething at twitter"

Some people have really long and awkward Twitter account names. Too bad, but they can use email or facebook or whatever instead, or in addition.

When asking for money, you fully qualify with the service you picked. Like a hair dresser telling you to "send 10 Nano to finecut@twitter".

There will be phising attempts, but that's the same with other solutions, like making a similar looking domain on opencap. At least here the service part is decided by AKA, there's simply no mechanism to register "@tw1tter"

# BUT IT'S NOT DECENTRALIZED!

Users get to pick one or several social platforms of their choice. All the name squatting and other policy handling is already done by Twitter, Google and other supported services. I think that's important, and we get it for free.

There's no reliance on OAuth or any other third-party API for querying, but a wallet may add that to grab profile info.

All AKA does it provide a way to make the mapping, along with a retrieval API. The important part is that it's open source and community driven. REST endpoints will always be somewhat centralized and I think that's fine for a service like this, especially if it's owned by the community.

# LONGEVITY, SECURITY and BACKUPS

Once integrated with wallets, how can we assure the AKA service is around 10 years from now? 

I think these facts help:

1. It's an uncomplicated design
2. It would be open source
3. It would be community driven
4. With small payments to help fund service/node/NanoCenter, there's incentive to keep it going.

The database is ultra simple, and API failover and database backups should be easy to implement.

# CHALLENGES

- Should deletions of associated accounts on social media be tracked? Initially we can require the user to unregister manually via aka.io.

- DDOS handling? At least querying is lightweight, and we can do decent throttling if api keys are added.

- What else?
