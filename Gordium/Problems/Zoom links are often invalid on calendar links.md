## #Problem: Zoom links are often invalid on calendar links
- Zoom's primitive is meetings, even as many people use it more like a phone call. 

### Links

Twitter Convo: https://twitter.com/JimmyCerone/status/1556417690536857600?s=20&t=qRD2YGGSpyxxdpxpUHGFKA

Podcast: https://open.spotify.com/episode/2PWT4qK1yQE0sYFNIafI1s?si=41753869b9f64ab9

### Examples 
- Jimmy & Zach's recurring meetings always having invalid links

### Levers 
- Source of Meeting
 - Cron vs Google vs Apple vs Zoom
- Role in Meeting
 - Host vs Attendee
- Size of Meeting
	- Zoom optimizes for large meetings, where this problem is less prevalent. 
- Visualization
	- Easy to test / see validation

## Crazy Solution
- Jimmy: Just in time Zoom generation. Leverages Zoom's API to make links right as you click them so they are guaranteed valid.
- Automated redirect when meetings are invalid 

## Solutions
- Zoom link test for Google Calendar
	- Shows a check or x by the link to say if it's valid
- Automatic redirect to personal meeting room as a fall back
- Integrated everything. Microsoft teams with outlook calendar
- Video calls instead of scheduled video meetings
	- Like Skype / Facetime used to be
	- Pushes notification when user calls another via SMS or something

### Bright Spots 
- Facetime calls are excellent in terms of reliability, though lack features (screen sharing got added)

### MVP 

## Questions 
- Why doesn't Zoom create more informative errors?
- Is there a real difference between recurring meetings, personal meeting rooms, and general links? 
- Does the source of the Zoom meeting creation influence things? 
- Why do Zoom meetings go invalid?

## Connections
- [[Search engines are opaque]] is similar because of the lack of information around the failure
- About Zoom
	- [[Waiting around in a Zoom meeting sucks]]
	- [[There are volume controls in zoom but not in real life]]
	- [You can get caught not paying attention in zoom]]

## Stage Ratings
- [totalMotivation:: 1]
	- [jimmyMotivation:: 2] 
	- [neilMotivation:: 0]
- [totalSpeedToFailure:: 1]
	- [jimmySpeedToFailure:: 1] 
	- [neilSpeedToFailure:: 1]
- [totalImpact:: 0]
	- [jimmyImpact:: 0]
	- [neilImpact:: 0]

## Category

## Source
- Jimmy & Zach's recurring meetings always having invalid links

## Research

## ID
[id:: 341]
