---
title: "Occam's Razor and the Second Outage"
excerpt: "When Cloudflare's network went down, so did the status page hosted outside it. One attack explained both failures in a single sentence. The evidence needed two."
tagline: "Two failures can share a minute and nothing else"
header:
  overlay_image: /assets/images/thought-provoking/occams-razor/false-perspective-detail.webp
  overlay_filter: "0.55"
  caption: "[Luke Sullivan, after William Hogarth, Satire on False Perspective (1754)](https://www.metmuseum.org/art/collection/search/365241)"
  teaser: /assets/images/thought-provoking/occams-razor/false-perspective.webp
tags:
  - thought-provoking
  - security
---

On November 18, 2025, requests through Cloudflare were failing. So was the status page you would open to find out what was happening. The page was hosted outside Cloudflare, with no dependency on the network that was struggling. Some responders, by [Cloudflare's own account](https://blog.cloudflare.com/18-november-2025-outage/#the-outage), suspected an attack aimed at both. There had been a run of large denial-of-service attacks recently. Why else would the two fail at the same time?

The timing was a coincidence.

You host a status page somewhere else so you can tell people what's happening when your own service goes down. For the responders trying to explain the outage, the page's independence was precisely what made its silence alarming.

## One cause sounds cheaper

The usual shorthand for Occam's razor is to pick the simplest explanation. There is a condition hiding inside that advice. The competing explanations have to do roughly the same work. If one leaves a stubborn observation unexplained, its neatness can't make up the difference. (The [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/simplicity/#OntPar) has the long version.)

One attack sounds cheaper than two unrelated failures. It fits into a single line in the incident channel. But that line quietly asks you to believe two things. Someone took down two independently hosted systems at once. And the same attack explains why the network kept recovering and falling over again. The timing was a reason to check. The number of causes in the sentence was a poor measure of how much it was asking us to believe.

There is a small version of the same trick in the engraving above, Hogarth's [catalogue of perspective mistakes](https://onlineexhibits.library.yale.edu/s/hogarths-topographies/page/perspectives). A woman leans from a window to light a man's pipe. The candle and the pipe are right next to each other on the paper. Follow the hillside and you can see where the man is standing. The picture saves an enormous amount of distance by putting those two objects side by side.

## The five-minute clue

Cloudflare's errors came in waves, and [the postmortem](https://blog.cloudflare.com/18-november-2025-outage/#the-outage) explains why. A job regenerated a Bot Management configuration file every five minutes, drawing from a database cluster partway through a permissions rollout. Depending on which part of the cluster answered, the job could produce a good file or one with duplicate entries. The oversized file crashed the software that read it. Each new file could bring the network back or send it down again.

By 14:24 UTC, according to [the timeline](https://blog.cloudflare.com/18-november-2025-outage/#remediation-and-follow-up-steps), Cloudflare had restored service in a test by swapping in the previous file. Six minutes later, a good file was in use globally and the main impact had lifted. The network now had an explanation with a mechanism, all the way down to why it had briefly got better.

The status page kept its place in the timeline. Explaining it had become a separate job.

## What the handoff keeps

A good handoff says only what the next shift can take as given. "Error rates rose across the network. The external status page is also unreachable. We're checking for a connection." You can have people investigating an attack while those three sentences are still true.

Ask someone, or an assistant reading the thread, to compress those sentences into one line and you might get "A suspected attack disrupted the network and its status page." *Suspected* is still there. The uncertainty about the connection has disappeared. The next person has to find it again, assuming it occurs to them to look.

There is a reason to want a short account. During an outage somebody has to tell the customer what happened, and the person on the next shift has a hundred messages to read. I would spend the extra sentence on the detail I was least sure how to join. It leaves the next person somewhere to start.

---

*The next person should be able to disagree with you.*
