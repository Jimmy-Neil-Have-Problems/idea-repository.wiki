## #Problem: Some sites are serve consistently bad content but rank high via SEO
- Lots of sites copy and paste content from more respected sites like Stack Overflow and pollute search results.

## Links
Podcast: https://open.spotify.com/episode/7egTsmWpNqCvX5QTpaA69F?si=4d5b9f31c9534974

Github: https://github.com/jimmyceroneii/search-engine-comparison

#### Examples
- Tutorialspoint.com is useless but always shows up first for my coding related questions.

#### Levers
- Models / Search Algorithm
	- Openness of these search engines is important. Many sites do not allow themselves to be crawled, meaning it's hard to aggregate
	- Customizability. Most of these search engines have limited ability to shape search results. 
- Popularity of Search
	- The more niche the search, the harder it is to find good content as it's easy to game the SEO.
- Funding

## Solutions
- Blacklist sites via your search engine (paid feature?)
- Community based SEO with scores assigned to certain sites for similar searches
	- Based on Reddit's upvoting system
- Decentralized web search
- Search engine that runs different search algorithms with different tunings to make it hard to game the system consistently
- Search engine aggregator that runs a search on many search engines at once and returns to you the consistent top ones
- Paid search engine that aims to prioritize results rather than advertising
- The choice mechanism from [[There's a lack of good info about local restaurants]] could be interesting here. Forcing you to choose between two results gives the search engine much more info about the quality of your results
- Search as a Service from Google which lets you customize your own rentable search engine
- Introducing Boogle, a proxy for Google that’s just Better Google Search. It’s a query expander. We predict the correct operators for your query, proxy Google’s results, and serve. - https://dcgross.com/a-new-google

#### Bright Spots
- [Marginalia](https://search.marginalia.nu/)
	- Independent DIY search engine prioritizing non-commercial content
- [Startupy](https://beta.startupy.world/) is curating search via human curators, much like the early web
- YouTube / Adwords allowing you to block specific ads
- [Neeva](https://neeva.com/)
	- Allows you to prioritize news sources you like
- Duck Duck Go
	- https://spreadprivacy.com/duckduckgo-revenue-model/#:~:text=We%20make%20money%20from%20private,t%20have%20any%20such%20histories.
- https://dcgross.com/a-new-google

## Connections
- [[Search engines are opaque]] is a clear part of the problem here
- [[The Age of Surveillance Capitalism by Soshona Zuboff]] has lots to say about the problems with Google in terms of the funding lever, both ethically and performance wise in terms of search. Her critiques are similar to [[Punished by Rewards by Alfie Kohn]] as well.
- [[Search engines cast too wide a net]] is part of the challenge specifically related to the search algorithm
- [[Even if you resolve an error on the terminal on the terminal, it's easy to forget how]] is a type of search problem
- [[Most of the content on the web is static and hard to learn from]] is getting at low quality web resources (partly caused by the domination of SEO as a consideration)
- This is one of the articles that drove our thinking: https://medium.com/startup-grind/what-every-software-engineer-should-know-about-search-27d1df99f80d

## Questions
- Does Google know it's a bad site but shows it to you because they are being paid? Or is Google dumber than we think and it's being played?
- Does Google allow you to blacklist sites? 
- What determines who Google bans? How fast would you have to type?
- How might you determine the quality of a search result?

## Category

## Stage Ratings
- [totalMotivation:: 1]
	- [jimmyMotivation:: 2] 
	- [neilMotivation:: 0]
- [totalSpeedToFailure:: 1]
	- [jimmySpeedToFailure:: 2] 
	- [neilSpeedToFailure:: 0]
- [totalImpact:: 1]
	- [jimmyImpact:: 1]
	- [neilImpact:: 1]

## Source
- Jimmy googling for tech help and finding spam and copycat sites

## Research
- https://www.theatlantic.com/technology/archive/2012/03/paul-graham-the-commons-and-how-google-stopped-being-google/254917/
- https://spreadprivacy.com/duckduckgo-revenue-model/#:~:text=We%20make%20money%20from%20private,t%20have%20any%20such%20histories.


## Alpha Experiment
- Could try using a boost in arc to make this a second attempt

Podcast Reflection: https://open.spotify.com/episode/077F1r3dXQZ0wIHAIVbpTo?si=530cd2a0e6f84718

1. First step is manually checking this out. Tried to search `Mao's Long March` on Google, Bing, Neeva, and DuckDuckGo and received the following: ![[Screen Shot 2022-09-10 at 3.27.01 PM.png]]
2. Second step is building out a simple Cypress setup to try this out: https://github.com/jimmyceroneii/search-engine-comparison/blob/main/README.md.

## ID
[id:: 237]
