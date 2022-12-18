## #Problem: Front end testing is flaky

### Examples 

### Levers 

## Solutions
- Run front end tests using a virtual machine and click capture software to lower variation.
- Shortcut to grab env variables when testing for cypress, fastlane has this on the command line
	- Allows for easy diagnosis for obvious errors like browser updates and the rest

### Bright Spots 
- Detox for Mobile apps is an anti bright spot as in its as flaky as it gets
- The React testing that uses HTML like checks is also an anti bright spot as it's terrible
- The only real bright spot is Cypress, which is the best thing out there at the moment

## Questions 
- Why is this so hard?
- Was it always this hard? Was there good testing in the early days of the internet when things were simpler?
- Is this a single page application problem? Are SSR apps easier?

## Connections
- [[Long running processes block you with no indication of completion time]] is a similar visualization and testing esque problem
- [[There is no way to test long term investment heuristics over time]] is similar in that it's hard to gather the correct information

## Stage Ratings
- [totalMotivation:: 0.5]
	- [jimmyMotivation:: 1] 
	- [neilMotivation:: 0]
- [totalSpeedToFailure:: 0.5]
	- [jimmySpeedToFailure:: 0] 
	- [neilSpeedToFailure:: 1]
- [totalImpact:: 0.5]
	- [jimmyImpact:: 1]
	- [neilImpact:: 0.5]


## Category
#Bud 

## Source



## ID
[id:: 103]
