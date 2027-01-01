---
title: "Offensive Security Labs"
date: 2026-11-03
type_badge: "Enterprise Work"
---

## Context

As time went on, I became the go-to person for offensive security on my team. Whenever a penetration test came up, I was the one executing it and making sure the quality was where it needed to be. The problem was that I was usually assigned to these engagements alone, with no one else from the team alongside me. That basically turned me into a single point of failure: if I were ever unavailable, the company would lose its ability to run penetration tests internally.

On top of that, I have a great relationship with my colleagues, and a lot of them have been eager to try penetration testing (it's easily seen as one of the most exciting sides of cybersecurity). During assessments, I'd sometimes pull teammates in, unofficially, to shadow or help me out, whenever they didn't have more urgent work on their plates, of course. But that was as far as I could go from my position.

## The Motivation

I wanted to give my team a better way to get hands-on experience with penetration testing. Since getting extra people formally allocated to client assessments was out of my hands, the best move was to build an internal environment where anyone could practice offensive security on their own time.

That's how I started putting together a series of practical labs stored in our private GitLab repository. The idea is simple: a collection of purposely vulnerable applications built to be exploited, each modeled after real vulnerabilities I've actually found in applications headed for production.

I know platforms like TryHackMe and projects like OWASP Juice Shop already exist, and they're great for getting started. My issue is that a lot of them feel too academic or a bit dated compared to what you actually run into on modern engagements. Classic SQL injections and basic XSS are much rarer in the wild than they used to be. Meanwhile, **business logic flaws** are everywhere, yet most public labs barely touch them. I wanted to build something with my own stamp of approval: labs that reflect the kinds of bugs I encounter most often and teach people what actually matters in a real-world test.

*This is still an active work in progress, so I'll be adding more technical details and specific lab scenarios as I build them out.*