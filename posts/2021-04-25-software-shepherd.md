---
slug: 'software-shepherd'
title: 'Software Shepherd'
date: '2021-04-25T19:22:00.000Z'
ogImage:
  src: '/images/blog/sheep-mosaic.jpg'
  width: 720
  height: 500
---

A few years ago, I changed my Twitter bio from Software Engineer to [Software Shepherd](https://x.com/styfle/status/1083763630108217344) for a number of reasons. I couldn't fit these reasons into a tweet so I wrote an entire blog post.

## Title

There are many different titles for very similar jobs and everyone has different ideas about which titles are more prestigious than others. Titles aren't standardized, so the same title could mean two different things at two different organizations. Here are some of the common titles I've seen in the wild:

- Coder
- Programmer
- Developer
- Engineer
- Technologist

And those are just the nouns...slap a few adjectives in front and you get _Senior Software Engineer_, _Full-Stack Developer_, and even _Principal Technologist_.

Do these titles have different meanings? Sometimes. But often they're the same position. Do people treat these titles differently? I think so. They probably even come with different salaries. But more than the money, some of these titles are better known outside of the industry.

Take for instance, meeting someone new at a party. When you meet someone, they typically ask two questions, "What's your name?" followed by "What do you do?" which really means "What's your job title so I can evaluate if you are interesting or wealthy enough to be worth talking to?"

I remember getting very different reactions when I could finally change my response from "I'm a cashier at BigCorp1" to "I'm a Software Engineer at BigCorp2". The former would usually stop the conversation or at least change the topic. The latter opened new social engagement and carried a higher status.

All that to say, I found that titles affected how I treated people and how others treated me. So I wanted to invent a title no one had ever heard before so it wouldn't have a good or bad connotation associated with it.

## Shepherd

In my limited creativity I came up with _Shepherd_, a word that doesn't hold the same connotation as _Engineer_. I admit, I was influenced by the term _Software Gardener_, a title that implies software starts as a seed that evolves and grows over time. This feels more like the software I've worked on.

Contrast Software Engineering with Civil Engineering where a bridge is engineered to remain steady, durable, constant, and basically "feature complete". Flexibility is designed into the structure itself so it can withstand changes around it, but the structure itself doesn't change.

Software Gardener is a clever title that captures this difference, but it implies a slow evolution over a long time. It doesn't capture the real-time chaos of software. That's why I prefer Software Shepherd.

Software Shepherd implies fast, autonomous livestock that might break if left unmaintained. Sheep without a shepherd can make [poor decisions](https://www.youtube.com/watch?v=bLZW-kWr1F4) so there is an active role for the shepherd.

Why is software autonomous? Doesn't it only do what we tell it to do?

Well yes, but when you have many people working on the same code with slightly different intentions over many years, the code doesn't remain the same. It's constantly changing one day to the next. And not just code, but upstream services that your code relies on can change or go down causing unexpected behavior. Distributed systems might run great for a year and then once scaled up hit corner cases, or maybe there's a single customer doing something unusual that causes P99 latency to spike for everyone, or perhaps there's a race condition that's only triggered in rare cases under load. The list goes on.

**Update 2026**: Software is even more autonomous today thanks to AI agents writing code and interacting with systems at an unprecedented rate. We now tell the computer what we want to accomplish and let it figure out how to do it. A shepherd doesn't tell each sheep where to place its next foot. Instead, the shepherd establishes boundaries, guides the flock towards a destination, and intervenes when a sheep goes astray. This might look like [sandboxes](https://vercel.com/sandbox), [evals](https://eve.dev/docs/evals), and [anomaly alerts](https://vercel.com/docs/alerts).

A shepherd role is not usually considered prestigious. Sometimes they don't even own the sheep, they're just hired hands. They might even live with the livestock. Shepherds sometimes work in groups to keep watch and guide the sheep. They work as a team towards a common goal. I'm starting to see the title "Member of Technical Staff" (MTS) become more common again to hide seniority level.

Finally, Jesus calls himself the [good shepherd](https://www.biblegateway.com/passage/?search=John+10&version=ESV), someone who lays down his life for his sheep. This is where my metaphor breaks down a bit, but the idea is that great leaders will set aside their own pride to help others.

## Conclusion

I made a fun title to be unique and remind myself how to work together with others, making sure to capture the complexities of both software and people.

As software becomes more autonomous, perhaps the value of a software developer will be measured less by how much code they write and more by how well they guide the systems that write it.
