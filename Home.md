Welcome to the bitquant-vasp wiki!

- tech notes (20230423)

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
