### Brendan's opinions on auth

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


#Frames has been thinking about Log-In too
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

##Other uses for your account:
At some point, we may wish to use the log in for other things.
For example letting people log in to vote on Program Items.
Or online voting on the Tin Ducks.
