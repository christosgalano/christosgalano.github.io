---
title: "Postel's Law"
excerpt: "Be conservative in what you do, be liberal in what you accept. The rule helped the early internet grow. TLS 1.3 shows what it cost."
tagline: "Strict outward, tolerant inward"
header:
  overlay_image: /assets/images/thought-provoking/postels-law/postels-law.webp
  overlay_filter: "0.55"
  teaser: /assets/images/thought-provoking/postels-law/postels-law.webp
tags:
  - thought-provoking
  - security
---

A client that wants to speak TLS 1.3 opens with the version number for TLS 1.2. Look for `0x0303` in a TLS 1.3 ClientHello and there it is, exactly where a TLS 1.2 implementation expects it. The versions the client actually supports go somewhere else, in an extension called [`supported_versions`](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.2.2).

The newest version of the protocol introduces itself as the old one. Two endpoints could agree on TLS 1.3 and still have to get past the equipment in between. Middleboxes had learned to expect the old numbers, and a handshake both ends considered perfectly valid could die on the way through. So the protocol [changed shape](https://www.rfc-editor.org/rfc/rfc9846.html#section-e.4) around what the network had come to expect.

That is Postel's Law, seen from forty years downstream.

## The rule

Jon Postel wrote it into the [1981 TCP specification](https://www.rfc-editor.org/rfc/rfc793.html).

> Be conservative in what you do, be liberal in what you accept from others.

For a young network, it was exactly right. Implementations were written by different people from a specification that couldn't anticipate everything. A receiver that rejected every small deviation would have talked to nobody. Tolerate the imperfect partner, stay precise yourself, and the network keeps working while everyone catches up.

Browsers took the idea further than anyone. They render broken HTML, unclosed tags and all, and the web grew partly because they did. It also meant every browser engine had to reproduce the same guesses about what broken markup was supposed to mean, until HTML5 finally wrote those guesses into the standard. The tolerance didn't disappear. It became the spec.

## Liberal about what?

Read the second half closely. What are we being asked to accept? A well-formed value we have never seen before is one thing. A message whose structure is ambiguous is another. A receiver can skip the first when the specification tells it where the next field begins. With the second, two implementations can make different guesses about where the message ends. Both appear to work until one has to talk to the other.

That second kind of tolerance is where security trouble lives. HTTP request smuggling is the clean example: a front end and a back end disagree about where one request ends, and an attacker lives in the gap. Nobody wrote a vulnerability. Two servers were each being generous in a slightly different way.

The cost of a private workaround rarely shows up in the pull request that adds it. A sender with a bug keeps shipping because the popular receiver makes sense of what it sends. Once enough traffic depends on that interpretation, every other receiver has to learn it, and the team that finally fixes the sender has a [compatibility problem](https://www.rfc-editor.org/rfc/rfc9413.html#section-4.2) on its hands. There is now an [entire RFC](https://www.rfc-editor.org/rfc/rfc9413.html) about maintaining protocols in a world that took Postel at his word.

## Practice with strangers

TLS found a better kind of liberal. With [GREASE](https://www.rfc-editor.org/rfc/rfc8701.html#section-3), a client advertises reserved values alongside the versions, cipher suites, or extensions it actually understands. A compliant peer ignores the unknown offer and carries on with what it knows. The reserved value exists only to exercise that behavior while there's still time to find the implementations that get it wrong.

The timing is the clever part. If the first unfamiliar value your service ever sees arrives with a real upgrade, the first sign that something in the path guessed wrong is an outage. GREASE sends a value nobody will ever need to select. You find out whether the door opens before you have to carry anything through it.

The handshake draws one more line. A server can skip an unfamiliar option in a list the client offers. If the server replies with a version the client never offered, the client [has to abort](https://www.rfc-editor.org/rfc/rfc9846.html#section-4.3.1). The first message leaves room for a choice. The second claims a choice was made.

## The next boundary

That line carries over to a versioned API. An event type a consumer has never seen can be skippable, if the contract says it is safe to ignore and says how. An unfamiliar value on the operation that authorizes a payment needs a defined failure. The question is what promise the receiver would be making by letting it through.

The old TLS version field shows how long an assumption survives once enough machines depend on it. If I want an API to accept new optional fields next year, I'd send one through the oldest supported client this week, and through the gateway too. The gateway may read the contract more literally than anyone remembers writing it.

---

*Demand little of others, promise much of yourself. Networks were not the first systems to run on that rule, only the first to write it down.*
