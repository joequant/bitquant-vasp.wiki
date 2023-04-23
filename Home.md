Welcome to the bitquant-vasp wiki!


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
