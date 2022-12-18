## #Problem: Recommendation engines are impersonal
- Recommendations and choices are poly-causal events heavily dependent on context. Culture, friends, and your mood all play huge roles which makes this a challenging problem to crack. What makes a "good recommendation" is difficult to define. Even the best in the world only get a coarse grained look at things (Netflix sees what you watch but uses proxies like time to see if you enjoyed it)
- In the past recommendations were primarily social. Now they are a mix of social and tech, which is weird. 

### Links
Twitter Convo: https://twitter.com/JimmyCerone/status/1573384108067225602

Podcast: https://open.spotify.com/episode/76Ru260rX897DjRyBPgP90?si=7d92788efbe24298

### Examples 
- Google, Amazon, Facebook, LinkedIn, etc etc.

### Levers 
-  Objectivity
	- How objective can we be about the item at hand? We have all kinds of proxies for this.
- Uniformity of Items
	- Movies, food, products are vary drastically in quality and purpose even when they appear to be related
- Replication
	- How likely is it you choose the same thing given the same conditions?
- Environment
	- Who are you with? Where are you? What's available?
- Taste
	- What do you like? 

## Solutions
- Pull in the best of [[Blockparty]] and combine it with something like a [[Netflix]] recommendation engine for your friends. 
	- Similar to Goodreads but for other things
- Utilizing mood / bio metrics in combination with proximity to others via Apple Watch / smart watch to predict what you might want to do
	- i.e. recommend taco bell when with these friends at this time and a nice restaurant with this person at this time based on your mood
- Build out personal recommendations with surveys to make your decisions more objective
	- Helps you eliminate unenjoyable things you do habitually. 
	- Could utilize this in combination with an apple watch or the like to gauge your bio metrics
- Peer to peer recommendation apps
	- Instead of using Yelp, we send recommendations for books & restaurants directly to friends via push notification (persist over time in one central place rather than using messages)
- [[There's a lack of good info about local restaurants]] tinder for restaurants solution for things like movies and books
	- Use the movies you've watched to predict what you might want to watch next

### Bright Spots 
- [[Startupy]]
- Our decision making process with friends, we check with friends about mood and options they want
- Goodreads "what  have you read before" onboarding process

### Alpha Experiments
- Implement a recommendation engine for ourselves to help pick ideas we'd like to talk about (and ideas our audience would enjoy)
- Utilize Goodreads want to read list that presents either or options when choosing your next book

## Questions 
- Why is there no peer to peer recommendation engine?

## Connections
- Similar to this [[Ninfex]]
	- Another alternative to [[Search engines cast too wide a net]]
- [[Some sites serve consistently bad content but rank high via SEO]] is part of the problem here because even human recommendations are warped to game SEO (food bloggers and the like)
- [[Ratings are deceptive to the human eye]] makes it hard to trust these recommendations
- [[The Age of Surveillance Capitalism by Soshona Zuboff]] discusses the challenges with this setup morally
- [[Nudge by Thaler and Sunstein]] discusses the science of choice and digs into what makes recommendations work.
- [[The Power of Habits by Charles Duhigg]] & [[Atomic Habits by James Clear]] dig into the habits that influence our choices
- Fundamentally a prediction problem and thus [[Black Swan by Nassim Taleb]] applies here. Most of the recommendations we get are bad or average. Some are way above average, changing our lives. 
- [[Search engines are opaque]] is connected because it we don't know why things are recommended. 
- [[Music is challenging to explore]] is similar because it is hard to find various domains 


## Stage Ratings
- [totalMotivation:: 2]
	- [jimmyMotivation:: 2] 
	- [neilMotivation:: 2]
- [totalSpeedToFailure:: 1.5]
	- [jimmySpeedToFailure:: 2] 
	- [neilSpeedToFailure:: 1]
- [totalImpact:: 0.5]
	- [jimmyImpact:: 1]
	- [neilImpact:: 0]

## Category

## Source
- https://www.reddit.com/r/Lightbulb/comments/mq949t/web_of_trust_recommendations/

## Research

## ID
[id:: 205]
