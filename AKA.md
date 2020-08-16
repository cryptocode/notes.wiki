_This is a brain dump of some thoughts I had on an alias system a couple of years ago. It was never fleshed out because Nanode aliases and the Canoe alias proposal happened. More recently OpenCAP has become a great option. A wallet can support multiple alias systems of course. Moreover, OpenCAP could probably be one of the supported platforms. All of this clearly needs more thought, but sharing in case someone finds it interesting._

# AKA

- "Also known as"

AKA is a proposal for an open source, community-driven service that associate email, Twitter, FB, GH and other well-known services to Nano accounts, and possibly other crypto currency accounts in the future. 

With a strong fuzzy search feature and integrations in wallets to grab profile images and names, I think this could provide a great user experience. As a bonus, it's quite easy to implement.

The social media giants already deal with name squatting and other issues, so this would be a pure mapping/query service. Who knows, it could potentially encourage deeper integrations by platforms if Nano takes off.

# UX - HOW TO REGISTER

**This is conceptually similar to how Keybase makes you prove ownership.**

## Option 1

Wallets sign the mappings using an input message like "service+username+nano account", emits a POST to aka. The platform-specific confirmation is then awaited, such as an email or message to a bot. The message will include the token (could simply be the signature in this option)

The benefit is that everything happens in the wallet and the mapping gets signed right away instead of optionally.
Downside is no enforcement of funding (pay to register), but if anyone wants to implement this service, they can ask for funding and wallets can implement that as an option upon registration.

## Option 2

Registration could work something like this:

1. User goes to `aka.io/register` where a QR code is displayed (or a payment processor).

2. User pays with the account he wants an alias for. He can also enter an account description.

3. After payment, a token is presented (probably just a GUID), along with instructions for all supported social platforms/e-mail.

## Examples

**E-mail**: Send email to register@aka.io with token in subject

**Twitter**: Send token to a bot (or NanoTipBot if the author wants to support this)

**Github**: Create a repository with the same name as the token (or something less stupid)

**Reddit**: Generate a link that the user clicks on. Very easy, and other sites may support this approach (Keybase uses it). Behind the scenes, this posts to registration subreddit which a bot picks up.

etc

You can associate multiple nano_ addresses with multiple social network and email addresses. In other words, there's a many-to-many relationship. Rationale later.

## REGISTERING BY PAYING

If we want the funding aspect, under option 2 when registering, requiring something like $0.5 worth of Nano when registering. Option 1 would likely just be a donation option.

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

The API relies on querying an "alias_map" table. This is an extremely simple table, but we do want to allow wildcard searching.
It should be easy to add replication and failover.

# SCHEMA

Something like this? It's important that the schema is tight so as much as possible fits in cache.

```
id: a sequence or guid
realm: int (1=nano, may support others in the future)
alias: string ("something@gmail.com" or "BillGates")
account: string ("nano_...")
confirmed: bool (TRUE=user has confirmed social account. If FALSE, this alias is not returned in queries.)
type: int (1=email, 2=twitter, etc)
description: string (optional)
signature: blob (optional, used for verified mappings)
created: timestamp
last_update: timestamp
last_update_reason: int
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

Longer term, however, having registration from wallets have a huge benefit: the wallet can provide a signature over the alias->account mapping immediately. Such mappings would show up with a Verified badge.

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


# ATTACKS

Account replacement: Hack AKA server and replace account mappings.

Mitigation: Allow mappings to be signed with the account prvkey. Wallets could verify this.
Signing could be done at a later stage, in supporting wallets or using a downloadable tool.

These accounts could show up with a "Verifed" badge in wallets.

AKA could provide an /api/v1/sign endpoint for wallets. UX would be "Verify my alias". The wallet has the private key, so it can sign the mappings.
