## Welcome!

### **What does the bot do?**
Whether you're recommending someone watch Boku no Pico, participating in waifu wars or discussing the best bathing scenes of the season, it's useful to be able to link an anime or manga series without having to head across to MAL, search for it and hyperlink it. /u/Roboragi takes away some of the pain - when you call it using a specific tag, it'll look up your request for you and post details like links to MAL/Hummingbird/Anilist, descriptions and the airtime of the next episode (if the series is still airing).

### **How do I use it?**  
You can call the bot by using specific tags on one of the [active subreddits](http://www.reddit.com/r/Roboragi/wiki/subreddits). Anime can be called using {curly braces} and manga can be called using <pointy braces> and light novels can be called using reverse square brace ]light novels[ (e.g. {Nisekoi} or <Berserk> or ]Utsuro no Hako to Zero no Maria[). {Single} <braces> ]will[ give you a normal set of information while {{double}} <<braces>> ]]will[[ give you expanded information.

But wait, there's more! There's a special request you can make which gives you a bunch of really cool statistics, including things like the total number of requests made, the top requesters on the subreddit in question and the standard deviation for all request (well, I think the stats are cool at any rate...). To make a stats request, just use any of the braces and the string "!stats" (e.g. {{!stats}} or <!stats>).

As a summary:

- {animename} will make a normal request for an anime series  
- {{animename}} will make an expanded request for an anime series  
- <manganame> will make a normal request for an manga series  
- <<manganame>> will make an expanded request for an manga series  
- ]lightnovel[ will make a normal request for a light novel series  
- ]]lightnovel[[ will make an expanded request for a light novel series  
- Any set of braces + !stats will give you a post that has a bunch of cool statistics in it

If you want to find a manga with a specific author (since some manga series' have very similar names), use the author search feature:

- <manganame>:(authorname) or <<manganame>>:(authorname)

Based on the amount of clutter Roboragi will generate, the size of its reply will scale as well:

- Having more than one expanded request in a post will turn them all into normal requests.  
- Having 10 or more requests will just generate the links and not any other information  (like genres or episode numbers).

### **Synonyms**

Roboragi also has an internal set of synonyms for various shows which redirects requests to the correct place (and they're occasionally used for a laugh). These are listed [here](https://www.reddit.com/r/Roboragi/wiki/synonyms).

There are also a number of "official" synonyms which are supported by the databases and not manually created (e.g. Oreimo, Danmachi). A list of these can be found [here](https://www.reddit.com/r/Roboragi/wiki/officialsynonyms), although it's difficult to list everything.

### **I made a mistake, how do I get my comment reprocessed?**  
By editing your comment and adding a mention to Roboragi (like this: /u/Roboragi), the bot will recognise you want your comment reprocessed and will look over your entire comment and edit its reply/make a new reply (if it completely failed to find something the first time). This system can also be used to make a request outside of the [listed subreddits](http://www.reddit.com/r/Roboragi/wiki/subreddits) - just add his username to your comment and he'll process it as normal.

There is one major limitation, however: since this system works off Reddit's "username mentions," you only get one reprocess per comment. If you're making a request outside the listed subreddits, reprocessing a comment is unfortunately impossible.

### **You just replied to me, but some of the information is wrong/missing?**  
While I do my best to get the right information I rely on external databases to supply my information, so there are always going to be places where incorrect information slips through the gaps. It could be any number of things, but more often than not it's because there has been a server error in one (or more) of the databases, one of the database's APIs have given me incorrect information/not given me anything at all, or the bot has mishandled some weird unicode character.

If you see somewhere the bot has stumbled please let me know [here](http://www.reddit.com/r/Roboragi) by including a link.

### **You didn't reply to me at all, why?**  
Your request may not have been findable (due to an error on my side or a misspelling), but assuming it *was*, it's likely an error with one of the databases (MAL/Hummingbird/Anilist). Unfortunately it's bound to happen at some point.

### **I'm a mod of a subreddit, what should I know?**
I'm happy to enable or disable /u/Roboragi on your subreddit if you ask, although you're welcome to ban him if you find that easier (a heads up would be nice so I can remove you from the list). One of my major concerns is providing a useful service while keeping your subreddits free of spam/walls of text (which is why I've got self-imposed limits on the number of requests), so if you think it's a bit much, but don't want it gone completely, feel free to give me (/u/Nihilate) a yell - I'm happy to make subreddit specific changes to what the bot's allowed to do.

### **What are the known issues?**  
- Things with multiple adaptations or seasons can be hard to find (only god knows which adaptation of Jojo's Bizarre Adventure you're going to get).  
- Shows that have multiple seasons with strange naming conventions act strangely due to the way the different anime database search engines work. Working'!!, for example, is found fine by Anilist, but not by MAL and Hummingbird.  
- Sometimes the descriptions given to me by MAL's manga results will include crazy HTML tags, which have been known to cause some strange behaviour.  
- Anilist's API may have some trouble with unicode like ½ and √. 99% of the time it's fine.

### **Where can I report issues/suggest features I'd like to see?**  
[Right here](http://www.reddit.com/r/Roboragi). Please use an appropriate tag.

### **MAL/Hummingbird/Anilist are shit, why don't you have X?**  
The sites I've included all have reasonably easy to use APIs, which make it easy for me to collect and process their data (MAL's XML can jump off a cliff though). If there's enough demand for a specific site (and there's a reasonably quick/easy way to get the data) I'm happy to add it. Make a suggestion over [here](http://www.reddit.com/r/Roboragi).

### **How does it work?**  
/u/Roboragi is constantly looking through a stream of comments and submissions given to it by Reddit. Once it detects that you've {called it} (or <called it>), it takes what you've put between the brackets and uses it to search various anime databases for your request. Assuming it finds something, it collates that data into a comment, adds the comment to its "already done" pile, tracks the requests it's fulfilled (along with the requester, the subreddit it was in etc.) and creates a comment - all within about 4 seconds.

### **Where can I use it?**  
For the full list of subreddits, see [here](http://www.reddit.com/r/Roboragi/wiki/subreddits). If you want to add or remove a subreddit, get one of the mods to give me a PM.

It's available for use in comments only.

### **Who made it?**  
Me, /u/Nihilate. One or two of you might know me as the guy that runs /u/YugiohLinkBot.

### **How was it made?**  
/u/Roboragi is currently written in Python, using [PRAW](https://praw.readthedocs.org/en/v3.0.0) to connect to Reddit. It uses PostgreSQL for its database needs and utilises APIs from [MAL](http://myanimelist.net/), [Hummingbird](https://hummingbird.me) and [Anilist](https://anilist.co). It's being hosted on a Raspberry Pi 2 B that's sitting in my closet.

### **What's a roboragi?**  
A poor attempt at making a Bakemonogatari joke (sorry, I stuttered).

### **Who is best girl?**  
Shinobu.