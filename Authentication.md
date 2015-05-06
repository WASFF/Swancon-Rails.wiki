## Brendan's opinions on auth

I've been giving this a *lot* of thought, and I'm thinking we need to change how we authenticate when people want to use the site.

I think we should switch to the following factors:

1. One-time login links
2. Google authenticator codes

Logins would then be via Email address and one or both of the above factors. 

The reasons being: 

1. The vast, vast majority of *users* of the system log in exactly once - to buy their ticket.
2. The vast, vast majority of users have forgotten their passwords.

There is some potential problems around committee login, but we could mandate that committees have to use Google auth, or add SMS auth for committee / WASFF ? 

I also think that the store should be operable without prior logging in, and with the emails being specified at check out, possibly per membership / merchandise (this accounts for when someone like Art or Fe need to buy tickets for their entire families in one transaction). We can then do a lookup based on email address, confirming disclaimers have been signed and email or provide some sort of signing screen on the website. (an advantage to email)

I don't think that we should be terribly worried about the situation where someone buys a membership and puts in the wrong email address - we simply need to make it *very* clear that the specified address will become a member and that's that. There is potentially some membership database churn but we're going to have resolution problems anyway and we'll likely need to work out ways of resolving that outside this context. 


## Frames has been thinking about Log-In too
I was thinking we should be externalizing our log-in to use OAuth and/or OpenID.
(Google authenticator, OAuth and OpenID all being 3 different related things)
The whole: Log in with Google/Facebook/Twitter.
This solves the forgotten password.

But onetime login links are a better idea.

The processing being:

1. Go to website,
2. Request login link, provide email address
3. Go to email account, 
4. Follow link in email
5. accesses the swancon website already logged in.
6. Close website, session ends. Link is already deactivated.

Is this correct?

## Michael's opinions on auth

I recommend outsourcing identity management to OpenID Connect too. Bonus points for allowing association of more than one OIDC identity per user account. :stuck_out_tongue: 

Relying on a single identity provider (eg. Google) will likely annoy those who have Reasons:tm: for not already having an identity there. Also, I expect that one day there will be convergence between the website users (who currently appear to be able to do little more than buy stuff) and livecon users programming the convention (oh wait, see "Other uses for your account below!").

It probably is a good idea to allow multiple tickets under one account (even if only to handle tickets for children, or other people lacking email). Perhaps a user should be able to purchase tickets that can be marked (either at time of purchase, or later on if the user discovers they can't attend after all) as "not for themselves". The "disclaimer signed" flag would therefore belong to the ticket instead of (or in addition to) that of the user.

I'm warming to the idea of one-time-login links though; it means that a user (or individual ticket) needs only an email address (or mobile number) associated with it, and it is no problem for multiple users/tickets to have the same email address/number. Note that a small number of users may find themselves having to unavoidably manually type a long URL if they wish to avoid using the website on a device other than where they received the email/SMS...

(And speaking of disclaimers, one day there may be more than one (eg. "WASFF disclaimer v2.0", or "rebel empire disclaimer", or "LARP battle 2019 disclaimer", etc) so some thought into that may need to occur too. But I digress.)

#What is the competition doing? 
##Frames:
To my knowledge there exists at least one other project with similar audience/requirements to SwancomCMS:
[OpenConferenceware](https://github.com/osbridge/openconferenceware).
(Actually It is much closer to a livecon alternitive, but still it has Auth.)
They use [OmniAuth](https://github.com/intridea/omniauth/)

OmniAuth permits a [giant (like many dozen) range of Auth options](https://github.com/intridea/omniauth/wiki/List-of-Strategies) -- including the aforementioned Google, facebook, twitter...)

(brendan) We used Omniauth for a while, allowing both Facebook and twitter logins. It seems like a great idea, until you realise that a non-trivial number of people have *multiple* of these logins (for ex. Twitter and Facebook), not necessarily with some sort of readable data that allows us to easily reconcile. So then you get into the situation where people have multiple accounts (Because they forget if they used twitter or Facebook to login). So then you need some sort of account merging system. It's not good. 

# Other (future) uses for your account:
At some point, we may wish to use the log in for other things.
For example letting people log in to vote on Program Items.
Or online voting on the Tin Ducks.