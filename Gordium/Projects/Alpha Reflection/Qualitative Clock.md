## The Problem
System one and system two [[Thinking Fast and Slow By Daniel Kahneman]] don't always play well together. Normally system one (the intuitive part of our brain) overrides system two (the analytical). Problem stemming from this make up the focus of the aforementioned book. I believes that clocks pose the opposite problem- there are times when system two kicks in when all we need is system one.  

## Levers
- Amount of information available 
- Accuracy 
- Whimsy 

## Solution Built 
#### Physical Construction
This beta is an Arduino based clock with a four digit, seven segment display. The time is set with the use of two buttons. This is all placed inside a 3D printed box. This clock does not use an external oscillator. While this does allow the time to drift, it was considered insignificant for testing the idea. 
#### Operation
The clock is set by the use of the two buttons. One sets the hour and the other sets the minute. During the day, the display shows the time. When it is night, the string "SLP" is displayed. The time of this sleep setting can only be changed by altering the code. 

### Levers pushed by Solution 
- This solution manipulated the amount of information lever by omitting the time during the night hours. 
- This did not address accuracy as almost all clocks achieve a level of accuracy beyond that which is required for humans. This prototype did not use an RTC (real time clock), so over the course of months it would drift out of time. I decided that this time frame would be long enough to test the idea, so the RTC was omitted. 
- This clock included no whimsy, a feature that I believe is central to the clocks success. 

### Weaknesses of Solution
This clock included no whimsy, nor did it have the ability to add any with the four digit display. 
The clock lacked an RTC, causing the clock to drift slightly. While this is a clear deficiency, I do not believe it to hinder its function as a prototype.  

## Proposed Changes
I propose using an e-ink display. This will give the leniency required to test whimsy. 

It will also be a building block for future alpha testing that requires display. 

## Continue? 
I believe this project should continue. The clock space on kickstarter is surprisingly active, and I have failed to test (as I have now come to understand it) a key feature of the solution. Even if the next prototype fails, I believe it will be useful knowledge ([[We do things for success and not information]]) and alpha fodder. I am not proposing this move on to a rev 3, instead I am advocating for it to redo the beta test. 

## Source
- [[Clocks can be detrimental to sleep]]