---
title: "OAuth 2.0 Connection to Internal LLM Provider"
date: 2026-11-25
type_badge: "Enterprise Work"
---

## A Little Bit of Context

My company has its own internal AI chat platform. It works just like ChatGPT or Claude: there's a clean web interface where you write a prompt and the model responds. It was built by an internal team so everyone at the company can use AI safely without having to worry about individual licensing or billing.

The great thing about this platform is that it gives us access to top-of-the-line models from providers like OpenAI and Anthropic. However, there was one big limitation: there was no public API to call those models programmatically. Everything was locked behind the web UI for human users only, which meant we couldn't build automated agentic workflows on top of it.

At the time, a few colleagues on my team were building AI agents to automate some of our internal security tasks. During development, they relied on individual LLM licenses tied to their personal accounts. That worked fine while building, but it created a clear roadblock for sharing those tools: if someone else on the team (like me, without an individual license) wanted to run one of those agents, how would it authenticate and call a model? That was an obstacle we needed to solve before anyone else could use their work.

## A Game Changer Appears

While they were still building out the agents, I got my hands on an internal tool created by a different team at the company: an AI-powered dynamic security testing (DAST) tool that used an LLM to orchestrate its tests.

Naturally, the first thing I did was start testing it to see how it worked under the hood. Since I had access to the source code, I dug into how it was connecting to its LLM, and realized it was talking directly to our company's internal AI platform. As it turned out, an API *did* exist after all; it just wasn't documented or widely known, and the developer of this tool was one of the few people using it to select and call models programmatically.

I immediately reached out to my teammates working on the agents to share what I'd found.

## Analyzing How It Works

After talking it through, we agreed on two steps: first, confirm that we could replicate the API calls reliably on our own, and second, get explicit approval from the platform owners before using it in our workflows so we wouldn't run into any compliance or governance issues later.

Since I had already been digging through the codebase, I took on the technical analysis. Looking closely at the authentication logic, I saw it was using an **OAuth 2.0 Device Authorization Grant** flow, which made total sense, given that the DAST tool ran from the command line.

Here is how the flow works:

1. The CLI tool requests a device code and prints a verification URL along with a short user code in the terminal.
2. The user opens that URL in their browser, which redirects to **Okta** (our identity provider), logs in, and enters the code to authorize the application.
3. Once approved, the tool receives an access token tied to the user's permissions on the internal AI platform and uses it to call the selected model via the API.

![OAuth 2.0 Device Authorization Flow Diagram](/images/oauth-device-flow.png)

Once I mapped out the whole flow, I wrote a quick Proof of Concept script to execute the authentication handshake, send a prompt to one of the models, and print the response. It didn't take long to put together, and it worked on the first try, proving we had a reliable way to connect our agents to the platform using each user's existing company access.

## How This Ends

With a working PoC in hand, all that was left was to check in with the team managing the AI platform to make sure we had the green light. While inspecting the code, I had also noticed a hardcoded `client_id`. In OAuth 2.0, the `client_id` is a public identifier for the application requesting access, so hardcoding it isn't a security secret issue, but that specific ID supposedly belonged to the DAST tool. Since we wanted to integrate this into our own team's agents, using another tool's identifier felt improper, so we also wanted to ask if we could register our own applications in Okta to get dedicated `client_id`s.

Because I had reverse-engineered the flow and built the PoC, I joined the meeting to walk them through what we had found and explain our use case. The conversation went smoothly, I laid out the technical context, and our request was straightforward. In the end, they gave us full approval to use the API and confirmed we were fine to reuse the existing `client_id` for our internal agents rather than registering new ones.

I was glad I could help unblock my teammates before that licensing limitation became a real bottleneck. Being able to look at unfamiliar source code, immediately recognize an OAuth Device Grant flow, and turn it into a working PoC in a short amount of time really paid off here.