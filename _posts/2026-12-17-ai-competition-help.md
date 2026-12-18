---
layout: post
title:  AI Only Somewhat Helpful in Cyber Competitions 
tags: [cybersecurity, ai]
---

<style>
  .post img {
    border: 2px solid black;
  }
</style>

This fall I did two cyber security competitions, [the National Cyber League](https://nationalcyberleague.org/competition) and the [US Cyber Challenge](https://uscc.cyberquests.org/), which were both new to me and fun! I learned a lot about cyber security techniques of course, but I was also intrigued by how much AI might be helping vs. hindering me and my competitors.

## Claude did help, but only so much 

As I mentioned in [a previous post](https://blog.katiebroida.com/ncl-claude-creep.html), during the NCL competition Claude was helpful for initial brainstorming if I knew enough to direct it. But if a topic was new to me or I didn't stop to fully explain everything I was doing to Claude, it would spiral and suggest steps that led to rabbit holes by focusing on small irrelevant details. I also tried not to use it too much to learn as much as possible. 

In the NCL competition Discord chat, opinion was less divided about whether AI was helpful: many players were absolutely certain that the competitors that finished in only a few hours with 99 - 100% accuracy *had* to be relying heavily on AI. Many people said they were frustrated with their outcomes and the feeling that they couldn't rank because they had decided not to use AI. While AI is helpful, I doubt it was a real deciding factor in the scores for the people that could finish the competition in a day or two. Likewise competing without AI is a fun challenge, but it doesn't mimic real world conditions, which is my ultimate reason for doing these challenges. 

## AI Resistant Challenges

Part of why AI chatbots weren't a complete leveling of the playing field is because some of the challenges seemed to be intentionally resistant to AI help. In particular many players in the NCL Discord mentioned that one of the hardest challenges was the final OSINT (Open Source Intelligence) challenge, OSINT 7. In fact the player KittypetWarrior made this funny and helpful Euler diagram that I thought illustrated the AI dynamic nicely:

<figure markdown="1">
![Euler diagram of OSINT 7 solvers vs. AI users]({{site.url}}/assets/images/2026/12/euler-diagram.png)
<figcaption markdown="1"> *Image credit to KittypetWarrior, thank you!* 
</figcaption>
</figure >

 OSINT 7 was my favorite challenge and I wish I could share more details about it, but NCL doesn't allow for post-game write ups. I think generally speaking I can say that I had an image of an item in the real world that I needed to find more information about online without knowing any names and without much information being available about this item. Checking out everything in the photograph and a  lot of careful googling got me really far, but it was impressive how much every little bit of the question I figured out did not unravel the rest as I had hoped. It was a good puzzle and AI just couldn't be much of a help without the information being widely distributed online. 

## Testing the AI beginner vs. Experts Theory 

 As I mentioned, I participated in the US Cyber Challenge this year, which was more of a cyber security multiple choice test than a more immersive capture the flag style challenge. My first attempt, I lightly used Claude for tool suggestions (again, trying to learn as much as I can!). I had three possible attempts and meant to come back and try again, but my first score was good enough to be invited to their cyber security learning camp this summer (hooray!). I signed up for the camp, but still had two tries left on this test, so I decided to experiment with relying entirely on AI. Attempt 2 I fed every question into Claude and clicked whatever it told me, and attempt 3 I did the same with ChatGPT (attempt 1 was mostly me with some minimal help from Claude). Here are my results:

![My three USCC attempt scores: 65.52, 89.66 and 86.21]({{site.url}}/assets/images/2026/12/USCC-final-grades.png)

As the screenshot of my results shows, my score greatly improved relying only on AI answers. I scored pretty similarly with both chatbots, my score went from 65.52 to 89.66 with Claude and 86.21 with ChatGPT. The questions on each attempt were the same, so it is a pretty good measuring stick for three different attempts. My improvement with AI as a cyber security beginner was impressive, but I didn't even come close to the top leaderboard:

![USCC US Leaderboard 2026]({{site.url}}/assets/images/2026/12/uscc-us-leaderboard-2026.png)


My AI augmented score doesn't even come close to breaking into the top 100, where I believe the lowest score was 93.10. Perhaps these people are using a different chatbot or AI system that's better than what I tried, but I'm not sure what that would be aside from the addition of expert knowledge. Interestingly I would have been pretty solidly on the [international leaderboard](https://uscc.cyberquests.org/fall2026_intlscoreboard.php) for even my non-AI score, so I'm not sure what's going on there. It's unsurprising that there would be less international competition in a US centric competition, but I'm guessing there is less AI usage as well based on the lower scores overall. 

My experiences with AI not supplanting expert knowledge show up in others' research as well. This article from the Harvard Business School is pretty representative of my experience: ["Gen AI Boosts Productivity, But Can't Turn Novices Into Experts"](https://www.library.hbs.edu/working-knowledge/gen-ai-boosts-productivity-but-cant-turn-novices-into-experts). I found this interesting:

> What really matters in terms of reaping AI's benefits, the study suggests, is the employee's "knowledge distance" from the task. … "If you have the appropriate domain expertise," McFowland says, "the work suggests that there are settings where AI can now allow you to produce knowledge-work outputs of similar quality as someone who spent years doing the job."

So perhaps AI can get you up to speed faster and boost novices, but it doesn't replace human judgement. Unfortunately as we're finding with all of the cyber security issues in our digital and physical infrastructure these days, a boosted novice can be formidable enough to cause some real damage and experts empowered to attack faster even more so.  