Welcome to the bitquant-vasp wiki!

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
