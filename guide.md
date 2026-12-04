## Solution Guide

This is a simple, step-by-step guide that demonstrates one way to capture the flag and dump the database in this CTF. Please note that this is not the *only* way to solve it, only *one* way. I encourage you to play around with the app and figure things out for yourself before looking at the guide.

That said, if you're still here and eager to see the solution already, then proceed to the next section.

## Initial Exploration 


First, let's fire up Burpsuite. You're going to use the built in browser (or you can use a browser configured to work with Burpsuite) for all tasks in this challenge. Take a look at the login page once you navigate to the link, where "host machine" is the machine running your web app: ``<host machine ip address>:5000``

![](images/page.png)

Now let's log in with the credentials provided in the [README.md](README.md): ``Test`` and ``User``. 

![](images/testlogin.png)

Turns out ``Test User`` is not over 18! Let's verify our identity by uploading our ID. Of course, this challenge would never require you to actually scan your ID, so all we need to do is click on that button.

![](images/idver.png)

Now that our "ID" has been processed, our age has been verified. This is what ``Test User``'s dashboard looks like.

![](images/dashboard.png)

But we can see up top that there is an `id` parameter with a number. Right now, `id=9`, so what if we change that to `id=1`?

Turns out this input field was insecure. Just by changing the number, we were able to exploit an IDOR vulnerability and gain access to the administrator's dashboard! Of course we get a flag for our efforts. 

![](images/adminpanel.png)

But there's more to the story than just that. Remember, the purpose of this web app is to prove that a database full of IDs (like the one we just "uploaded") can be easily compromised. How do we do that, though?

Let's log out and head back to the login page.

![](images/page.png)


We're going to try and dump the database via an SQL injection. In a real production environment, you don't always know whether SQL injection is even possible, and for the most part, compromises can happen through a variety of means, usually through phishing or exploit chains. But for the purposes of this CTF, we're going with a classic SQL injection.

First, we turn on Intercept on Burpsuite and start testing for SQL injetion vulnerabilities. First, we append a classic ` ' ` to `User` to see if it throws any errors.

![](images/error.png)

Good news, it does. Better yet, the system reveals that it's using MariaDB!

Now we can abuse this knowledge and craft an SQL payload that will dump the database. There are a variety of ways to do this and testing them all takes much trial-and-error. I saved you the trouble and put together this command. Go ahead. Copy-paste it. 

`' UNION SELECT address, id_number FROM users -- -`

To use it, fill the first name with our default credential: 

`Test`

and then fill the last name field with that payload:

 `' UNION SELECT address, id_number FROM users -- -`

This returns a crazy response where the source code of the entire application (and more) is dumped. Here's a screenshot; I won't show too much because it's very sensitive data.

![](images/responseerror.png)

So now that we have confirmed that a query like this will output debugging information,let's change that payload to this: 

`' UNION SELECT '2000-01-01', GROUP_CONCAT(id_number, '-', first_name, '-', last_name, '-', address) FROM users -- -`

![](images/dump.png)

And just like that, all the data has been dumped in the response. Every single entry in the database: people's first names, last names, dates of birth, and "unique" driver's license number. If this were a real database full of real IDs, that mess of text would consist of real information, and all that sensitive data would be free for the taking. 


