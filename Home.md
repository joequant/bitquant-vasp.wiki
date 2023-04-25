Welcome to the bitquant-vasp wiki!


Regulatory notes (20230425)
---------------------------
One thing about the Hong Kong administration is that they turn out to be excellent
administrators but lousy politicians.  This is because Hong Kong administration 
is based on the colonial model in which all of the important decisions were made in
London and just communicated to local administrators.  Much of the Hong Kong government
(and Hong Kong society) has not got the memo that the British Empire fell a few decades
ago.  

You would think that they would take their orders from Beijing.  The trouble with this
is that China is freaking huge, and Beijing is just totally overwhelmed with running
a nation of 1.4 billion people to micromanage things.  So this means that Hong Kong has
to figure things out for itself.

But one thing that makes dealing with the HK government a lot less frustrating is to 
imagine that they are just robots.  Whenever I hear the SFC staff talk, I just imagine
that they are robots, and this massively decreases the frustration.  The trouble is that
the robots are looking for someone to tell them what to do, and if you have ten different
people telling them to do ten different things, they react badly, and if they have to
come up with a vision, they also react badly.

I am looking forward to Julia Leung's talk at Bloomberg on Thursday, but my impression is
that the SFC has no vision for developing crypto in Hong Kong, and so they are just relying
on some one elses vision.  The trouble is that the people that they are listening to are
mostly interested in perserving the status quo, which I don't think will work.

It turns out that I have a vision for Hong Kong and it is based on the idea of small shop
keepers and small businesses.  Because HK was a colonial society, the people in the local
elites were never creative or innovative and most the money they made involved being middlemen.
The people that really built the city were the people that ran small shops and restaurants,
and a lot of what they did was just to survive.

So the vision that I have is to have a lot of small exchanges connected by a massive network.
It turns out that a network of small exchanges gets you fault tolerance because a single node
cannot bring down the network, but with a network you get massive scale.


Technical notes (20230425)
--------------------------
Okay I made the first test deposits into the exchange.  The trx deposits weren't
working at first because I didn't turn on the configuration files and I didn't 
activate the wallets, but then it worked.  The one gotcha is that I sent a small
amount of TRX into the wallet for USDT.  Right now I am looking at trying to get
the private key of the wallet to reverse the transaction.

https://github.com/Polygant/OpenCEX-backend/issues/107

The only show stopper at this point is that I need a mechanism to white list new
people coming in since the thing I am trying to get from the SFC is a restricted
license that allows me to just service professional investors.  One reason for this
restriction is that if the SFC just ignores me and pulls my license, I will go to
court and demand that the SFC explain what public interest is served if I don't 
service the general public.

https://github.com/Polygant/OpenCEX-backend/issues/108

I really, really, really like OpenCEX.  It still has some rough spots, but the basic
architecture is excellent so this is what I like

* open source - I can debug and see what is happening.
* component architecture - everything runs with a specific component and you can dump
the logs for a specific component to see what is happening
* extremely responsive support - the developers on their telegram chat is very good.

So the big advice I have for people doing devops is to get familiar with the logs.

Regulatory notes (20230424)
---------------------------

So one thing that I like about Hong Kong is that it is small and that everyone
ends up knowing everyone else and it turns out to be a small community.  So the
thing about the SFC is that one thing that I like about them is that they are open
to listening to people and they have very good motives.

However, the issue with HK regulation is that the regulators in Singapore and Dubai 
see themselves as airline pilots whereas HK regulators tend to see themselves as
football referees.  So the good thing is that they will listen to people and then
make policy accordingly.  The trouble with this system is that they tend to less to
a small subset of the HK community (i.e. they listen to bankers in Central) and so
when it comes to policy, some voices are underrepresented or not represented at all.

In particular, the people that the SFC listens to you almost universally have legal
and finance backgrounds and do not have technological backgrounds.  The way that things
have worked in the past in Hong Kong are that the finance and marketing people make the
decisions and then then tech people just are seen as maids and drivers.  The trouble 
with this is that a lot of policy decisions fundamentally involve tech.  In particular
a system which relies on public consultations for existing businesses does not take 
into account the interests of businesses that do not exist.

As an example of how tech affects policy, the fact that I can put together an exchange
in a month or two is something that I don't think the SFC is aware of, and the fact
that the licensing system that the SFC is putting together will just kill any new technology
is something they also are not aware of.  Now if there were some industry group that could
put those issues on the table, I could just save myself some time and do other things but
there are none.

Finally the SFC (like much of the Hong Kong government) are great administrators but lousy politicians.  So
the Hong Kong bureaucracy was set up so that all of the big decisions were made inn London and
the local civil service just received instructions and carried them out.  The problem is that
crypto regulation involves issues that are way way outside of a simple administrative issue.
So the SFC just wants someone to tell them what to do.  There's no real set up for doing this
so that in the end the SFC listens to the "Central crowd" (i.e. bankers and real estate moguls)
to tell them what to do.  The issue then is that there are significant groups outside of this
small circle, that the SFC has to get input from.  At this point we get into issues about how 
Hong Kong is run and global geopolitics.

Tech notes (20230423)
---------------------

Just FYI.  If anyone wants to set up their own exchange before the 1 June 2023
deadline contact me on telegram on @joequanthk.  I am helping some people get 
exchanges up and running.  While I do not have the time to set up any more 
exchanges, I can help with letting people know what has to be done.  In particular,
it will save a ton of development time/effort to use the same exchange platform.

Also I am pretty active on both the Bitcoin Association of Hong Kong telegram
group and the Fintech Association of Hong Kong slack group.  The other thing is
that I will be attending the lunchtime event sponsored by Bloomberg to discuss
with the head of SFC.

General status (20230423)
-------------------------

I've been pretty quiet because I don't want to make a big announcement and fail
to deliver.  If it turned out that it was just too difficult to set up my own
exchange, I would have had the option of just backing off.  However, at this
point I have the software in good enough shape so that we can to for launch.

One thing about the exchange I am setting up is that the amounts are going to be
intentionally low.  I don't think there will be more than USD 10k ever on the exchange
and I am intending to focus on users in East Africa that are going to be doing 20 USD
transactions.  

The good news is that we have plenty of time before 1 June, and I plan to file the
corporation paper work after 1 May.  The issue with filing the corporate paperwork
is while the fees are relatively low, the work you have to do to maintain a HK
corporation is annoying.  It is not that much work, but you will get hit by fines
and bad legal experiences if you miss a deadline or fail to file a form, and 
so I don't want to set up a company just to have to unwind it.

The thing is that I have some existing companies, but for the VASP, right now I am 
inclined to create a fresh company so that I don't end up with any legacy.

Also next week Julia Leung of the SFC is having a lunch time talk with Bloomberg, and also
HKMA is having a big meeting with the banks and crypto firms on the 28th.

In my case, I don't need a bank account for my company since I am going full crypto.  
If need cash, then I just go old school and find an OTC trader in Tsimsatsui and just
convert crypto to paper fiat.

Tech notes (20230423)
---------------------

Having good progress getting OpenCEX up and running.  The issues I have run into are
configuration issues and things were the result of configuration.  The legal deadline
for setting all of this up will be June 1, and there seems to be plenty of time.

So the issues that I have run into are:

* I wasn't copying things into the front end correctly.  So you need to make sure that
the environment variables are exported to get envsubst to work
* firefox developer mode is really useful because once you see that its pulling in the
wrong variables you can fix it
* Getting it hooked up with gmail is what I am trying to do right now.  There are a lot of
gotchas
** you have to use v2 recaptcha
** the password you use to connect to smtp server is a special app password which you have to generate
** the username to smtp has to be the full name of the account
* I had to remove HK from the blacklist and then replace all of the "country" with "country/region" (i.e.
people are really touchy about that)

One nice thing is that the system puts out a lot of logs and you have access to source so
that you can see what is going on any why something broke.  Also rebuilding the system turns
out to be very nice.
