## #Problem: Forgetting to push code slows down a project

### Examples 
- If I have done tons of work on a branch without pushing and then I'm out sick, my team can't pick up the work. 

### Levers 
- Completeness
- Quality of Code

## Solutions
- Joe's transit command but automated
- GitHub Copilot esque AI that commits for you, with auto-generated semantic commit messages

### Bright Spots
- GitHub Copilot is interesting in that it speeds up a project by auto completing and suggesting lots of code. It doesn't solve the failure to push, but it's a step in the right direction in terms of productivity gains. 

## Questions 
- Do people do this? Why or why not? 
- Could you do this selectively based on the checked out branch (don't want this on main)?
- What time frame (15 mins) would work? 

## Connections
- Some would argue [[Extreme Programming Explained by Kent Beck]] that you should push all the time, even if something is incomplete. I worry I will forget stuff ([[Humans have limited memories]]) and so I wait to push. It'd be nice for my system to just do it for me, or remind me / ask me if I want to. 

## Stage Ratings
- [totalMotivation:: 0.5]
	- [jimmyMotivation:: 1] 
	- [neilMotivation:: 0]
- [totalSpeedToFailure:: 1]
	- [jimmySpeedToFailure:: 1] 
	- [neilSpeedToFailure:: 1]
- [totalImpact:: 0]
	- [jimmyImpact:: 0]
	- [neilImpact:: 0]

## Category
#Bud

## Source
```#!/usr/bin/env bash

git add . && git commit -m "transit commit" && git push
	
```


## ID
[id:: 101]
