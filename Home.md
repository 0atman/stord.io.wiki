![logo transparant-white-no-tagline](https://cloud.githubusercontent.com/assets/114097/12648354/85c6710a-c5d1-11e5-95c6-05603b1ef39a.png)

A key-value REST collection for simple web apps. To paraphrase [Aaron Swartz](http://webpy.org/philosophy):

_**Think about the ideal way to [store data in a web app]. Write the code to make it happen.**_


Stord.io is a key/value store. This is often modelled as a hashmap or a dictionary in programming languages.

Represented in javascript, a response to a query for `/key/name` could look like this:


{% highlight javascript linenos=table %}
{
  "name": "stord.io"
}
{% endhighlight %}

Under the hood, stord.io is powered by the proven and scalable Redis database, with a thin python application wrapper, based on Flask. Redis is fast. Like, REALLY fast.

Any string data can be stord. If you need to namespace your data, the redis community have the answer, prepend your keys with your namespace (eg, `mynamespace:mykey`). Stord.io doesn't assume anything about your data, make whatever nested schema you want!

#Roadmap

I am very excited about augmenting stord.io with lightweight features that will align with the project's minimalist philosophy. Here are some ideas I'm working on:

 - https (this must happen before beta, as api keys are currently sent in the clear)
 - Searching of keys and values
 - Bulk download/upload (giving us backup and restore)

Am I missing a killer feature? Email me at <contact@stord.io>, and I'll probably put it in!

When the alpha test comes to and end I'll relaunch stord.io in beta, and switch to a freemium model. I will engage the alpha testers to see what the right figures should be, but it will most likely be something around the $1/month and $10/year range, with a discount for alpha users.