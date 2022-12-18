### Jimmy's Edition 

## The Problem
Neil and I are idea machines. We cranked out hundreds of ideas this year. Not all of them were winners. To help keep us sane, we utilize a process, starting with recording a podcast about our most promising ideas. From there, we decide whether to continue working on them. 

Previous to now, the process of choosing which ideas to record involved Neil sifting through the list of ideas to find a couple candidates. While this process was fast and easy, it baked in lots of bias and noise from both of us. 

## Solution

Thanks to our [[There's a lack of good info about local restaurants]] setup, we had a [basic implementation](https://ideas-sorter-nextjs-py.vercel.app/) we liked for sorting through lots of options. After a little bit of tweaking, this setup ended up working as the alpha experiment. 

The basic system consists of a script that reaches out to Trello and pulls down 10 random problems from our list. Another script then generates a list of "matchups" which pit problems against each other. Finally, our website allows us to pick between options and see which we chose most and least often. 

The most often chosen heads over to the podcast while the least chosen goes straight to Obsidian and doesn't pass go. 

## Strengths of Solution
For me, the real question about whether to continue with the current solution is whether it passes the "good enough" test. Does it do the job? 

So far, yes. The current solution is easy to maintain, free, and flexible. 

To maintain the website, I run 2 scripts, copy & paste a couple of times, and then push to a Github repository. From there, Vercel automatically deploys the result. It's stupid simple and takes 15-20 minutes each week. 

Better yet? It's free. Thanks to Vercel's generous free tier and the fact our product only has 2 users, Neil and I, we pay nothing. If we ended up scaling this product, that would change. But as this is an internal tool only the two of us use, it's easy to say this will remain free. 

My favorite part about the solution is it's incredibly flexible. We can make changes whenever we need to and within minutes they are out and ready to test. There's only one moving part here (the website) and it's automatically deployed. 

Since creating the sorter, I've even used it to help me pick my favorite book & article of the year. Adapting our solution to that use case and then back to the idea sorter took less than 10 minutes. Thanks to the simplicity of the solution, we can use it for many different things. 

I'm painfully close to calling this work "good enough." It gets the job done quickly and easily and it's free and flexible. What more could I want? 

## Weaknesses of Solution
While Neil and I run a tiny operation, there's already a lot to do. There's 2 podcast episodes a week to record, 2 podcast episodes to edit, 2 episodes to listen to, 2 episodes to research. It doesn't sound like much, but it adds up. 

All these little tasks make it all the more likely we let something drop (or do it badly). If you follow us, I'm sure you've noticed one or the other happen from time to time. Eventually, we'd love to hire these processes out (especially editing), but since we do this as a side project, we don't have the funds. 

Thus, when we can automate a manual process, it's tempting. I always say it's not the time work takes, but the sheer number of tasks that gets you in the end. Our working memory is limited and each task takes up a mental "byte." 

Automating the process is possible, but not trivial. We'd need to move the scripts to the "cloud" to run automatically at a set time every week. Further, we'd then need to update the website with the results of the cron job. Alternatively, we could integrate the function of the script into the website itself. Whichever approach we take would require more precious time. 

Is the overhead worth it? As the solution stands now, I don't think so. It's so darn simple that a complex infrastructure setup doesn't feel warranted. That said, if we wanted to make our sorting smarter and persist our choices, we'd need to upgrade our solution. A smarter solution could result in dividends for many of our other choice based products, both in the infrastructure and website. 

If we see ourselves making the choice algorithm more complex and sharing that with other products, I think it makes sense to invest the time to upgrade our infrastructure in tandem as that adds institutional knowledge for us. 

## Proposed Changes

There are two main types of change internal to the project, each which depend on other projects. We could upgrade the infrastructure or the choice algorithm. The value of doing both upgrades (I believe they are tied together) is dependent on our future usage of the solution in other problems. 

## Continue? 

Since we see ourselves building many other choice based solutions, I believe the idea sorter is worth continued investment. Building out the infrastructure first makes the most sense as that is institutional knowledge we lack that will directly help us better build out future projects with shared website code. 