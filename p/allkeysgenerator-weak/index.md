---
title: "The case of the linear key: allkeysgenerator"
short: >-
  How I discovered the extremely insecure algorithm behind an undeservingly popular "secret key" generation website.
date: 2026-12-13
---

*(This article does not contain links to the site that is the topic of this article, which has since been defunct and was replaced with a questionable advertisement site.
Standard precautions are taken to discourage textual references to the domain from being automatically recognized as links.)*

*TL;DR*: If you have any keys generated on allkeysgenerator\[.\]com for encryption, JWT secrets, etc., assume that they are *already compromised* and *rotate them immediately*.
Replace these keys with *locally and securely* generated keys.

Semi-recently, a case of the [private key 4][four] has been on the minds of a lot of technical folks.
Given that the 4 situation has mostly settled, I thought I could share about something I investigated earlier this year that is completely unrelated, but also involves some bad keys…

[four]: https://bugzilla.mozilla.org/show_bug.cgi?id=2083449

## The curiously insecure key

Hoshino&nbsp;Lina discovered on 2026-05-27, as described in a [Fediverse post][lina-1], that a piece of software uses the following mystery key to XOR-obfuscate its configuration files:

[lina-1]: https://vt.social/@lina/116646751009129864

```
p3s6v9y$B&E)H@Mc
```

It's notable that this key seems to have hilariously bad entropy.
Uninterleaving pairs of characters gives `psvyBEHM` and `369$&)@c`.
`3`, `6`, `9` forms an arithmetic sequence, advancing 3 per element.
Similarly, `psvyBEH` is also formed as taking every third element of a substring of the ASCII letters, lower then upper:

<pre><code>…<u>p</u>qr<u>s</u>tu<u>v</u>wx<u>y</u>zA<u>B</u>CD<u>E</u>FG<u>H</u>…</code></pre>

A web search by Lina uncovered a [Pastebin.com paste titled "1,000 128bit keys"][pastebin-1] containing the exact same key, among a thousand similar ones.
For archival purposes, the text file is also available here as [`dataset1.txt`][dataset1] (17&nbsp;KiB).

[pastebin-1]: https://pastebin.com/0UTJYhBA
[dataset1]: dataset1.txt

A cursory analysis shows that the other keys seems to show the same "arithmetic sequence" relationship.
However, it seems to be "imprecise" sometimes.
For example, while the mystery key `p3s6v9y$B&E)H@Mc` appears a few times, the similar `p3s6v9y$B&E)H@Mb` (with `b` at the end) appears once as well.

## Initial analysis

Since at the time no plausible theory was proposed, I got down to work.

```
>>> from pprint import pprint
>>> with open("dataset1.txt") as f:
...     data = [ s.rstrip("\n") for s in f.readlines() ]
>>> pprint(data)
['@McQfThWmZq4t7w!',
 'E(H+MbQeThVmYq3t',
...
 '%D*G-KaPdSgVkXp2']
```

Let's gather some more information about the "plus&nbsp;3" pairs we found earlier.
Namely, what characters come two after `a`, `b`, etc., and how often?

```
>>> from collections import Counter, defaultdict
>>> skip_pairs = defaultdict(Counter)
>>> for line in data:
...     for i in range(len(line) - 2):
...         skip_pairs[line[i]][line[i + 2]] += 1
```

```
>>> pprint(sorted(skip_pairs.items()))
[('!', Counter({'%': 202, '$': 8})),
...
 ('2', Counter({'5': 202, '4': 8})),
 ('3', Counter({'6': 203, '5': 10})),
 ('4', Counter({'7': 204, '6': 8})),
...
 ('W', Counter({'Z': 203, 'Y': 8})),
 ('X', Counter({'2': 205, 'Z': 8})),
 ('Y', Counter({'3': 203, '2': 8})),
...
 ('v', Counter({'y': 203, 'x': 10})),
 ('w', Counter({'z': 203, 'y': 7})),
 ('x', Counter({'A': 204, 'z': 9})),
 ('y', Counter({'B': 202, 'A': 9})),
 ('z', Counter({'C': 204, 'B': 8}))]
```

Hmm, this is a surprising discovery: Most characters have one character that comes two after it ~95% of the time, and another ~5% of the time.
The "rarer" character seems to be the more common character "minus one", in some sense.
As you might expect, `5` comes before `6`.
And as we guessed earlier, `z` comes before `A`.
We seem to also learn that before `2` comes `Z`, not `1`.

It also looks like the order comes in a single cycle.
Let's extract this order, (ab)using `graphlib.TopologicalSorter`:

```
>>> graph = {}
>>> for ctr in skip_pairs.values():
...     [(common, _), (rare, _)] = ctr.most_common()
...     graph[common] = {rare}
>>> del graph["a"]  # Break cycle at arbitrary point
```

```
>>> import graphlib
>>> sorter = graphlib.TopologicalSorter(graph)
>>> charset = list(sorter.static_order())
>>> print(len(charset))
66
>>> print("".join(charset))
abcdefghjkmnpqrstuvwxyzABCDEFGHJKMNPQRSTUVWXYZ23456789!/$%?&*()-+@
```

The guess that it's a single cycle was correct.
Otherwise, the topological sort would have failed with an error.

Therefore, the character set is these characters in a single, 66-element cycle:

- The lowercase ASCII letters, except `i`, `l`, `o`
- The upper ASCII letters, except `I`, `L`, `O`
- The ASCII digits, except `0` and `1`
- The symbols `!/$%?&*()-+@`

Let's check for sure that's all:

```
>>> set(charset) == set("".join(data))
True
```

Yup, that is all.
This character set also makes a little bit of sense, since the omitted letters and numbers are potentially confusable.

## Cryptography or crystallography?

While we're at it, maybe there's something interesting about the adjacent pairs i.e. 2-grams as well?

```
>>> pairs = defaultdict(Counter)
>>> for line in data:
...     for i in range(len(line) - 1):
...         pairs[line[i]][line[i + 1]] += 1
>>> pprint(sorted(pairs.items()))
[('!', Counter({'z': 116, 'A': 110})),
 ('$', Counter({'B': 118, 'C': 110})),
 ('%', Counter({'C': 118, 'D': 110})),
 ('&', Counter({'E': 119, 'F': 107})),
...
 ('z', Counter({'$': 119, '%': 109}))]
```

Ah, a similar pattern, but with a roughly 50/50 split between two possibilities.
Also, it's not "plus&nbsp;3" anymore.
But maybe it is still plus some other number?
Since we know the exact ordering, let's translate these into indices:

```
>>> for key, ctr in sorted(pairs.items()):
...     i_key = charset.index(key)
...     successors = [charset.index(succ) for succ in ctr.keys()]
...     deltas = [(succ - i_key) % len(charset) for succ in successors]
...     print((key, i_key, successors, deltas))
('!', 54, [23, 22], [35, 34])
('$', 56, [25, 24], [35, 34])
('%', 57, [26, 25], [35, 34])
('&', 59, [28, 27], [35, 34])
...
('w', 19, [54, 53], [35, 34])
('x', 20, [54, 55], [34, 35])
('y', 21, [56, 55], [35, 34])
('z', 22, [57, 56], [35, 34])
```

(The `... % len(charset)` part is to handle the fact that the character set is a cycle.)

Looks like it's either plus&nbsp;34 or plus&nbsp;35.
Does this make sense?
The average delta is `34.5`.
`(34.5 * 2) mod 66 = 69 mod 66 = 3`, so yes, it makes sense that two after a char comes it plus&nbsp;3.
But since it's pretty much always `3`, it suggests that the distribution of `34` and `35` are not uniform.

Let's perhaps check the delta each pair from the original strings.
Maybe there's some pattern.
For easier visual analysis, I'm going to draw each 35&nbsp;as&nbsp;`@`, and each 34&nbsp;as&nbsp;`.`.

```
>>> ix = { c: i for i, c in enumerate(charset) }
>>> draw = { 34: ".", 35: "@" }
>>> for line in data:
...     print(" ".join(
...         draw[(ix[line[i + 1]] - ix[line[i]]) % len(charset)]
...         for i in range(len(line) - 1)
...     ))
. @ . @ . . @ . @ . @ . @ . @
. @ . @ . @ . @ . . @ . @ . @
. @ . @ . @ . @ . @ . . @ . @
. @ . @ . @ . @ . @ . @ . @ .
. @ . @ . @ . @ . @ . @ . @ .
. @ . @ . @ . @ . @ . @ . @ .
. @ . @ . @ . @ . @ . @ . @ .
@ . @ . . @ . @ . @ . @ . @ .
@ . @ . @ . @ . . @ . @ . @ .
@ . @ . @ . @ . @ . @ . . @ .
@ . @ . @ . @ . @ . @ . @ . .
@ . @ . @ . @ . @ . @ . @ . @
@ . @ . @ . @ . @ . @ . @ . @
. . @ . @ . @ . @ . @ . @ . @
. @ . @ . . @ . @ . @ . @ . @
. @ . @ . @ . . @ . @ . @ . @
. @ . @ . @ . @ . @ . . @ . @
. @ . @ . @ . @ . @ . @ . @ .
...
```

Whoa... there is definitely a pattern:

- The deltas *mostly* alternate between 34, 35.
- However, sometimes the pattern "slips", and the delta is 34 twice in a row.
- Viewing all the deltas as a matrix, the "slips" are also somewhat visible as "fault lines" going diagnonally down.

It's probably not a great sign that your "128bit" keys are not only *cryptographically* non-random, but also *crystallographically* non-random.

## Locating the source

Having made no further progress than this, I decided to gather more information.
Lina's post states that there were a few other occurrences found on the web.
If one of these keys were used by one software developer, perhaps there were more users?

Search a few keys from `dataset1.txt` [on GitHub][gh-search-1] reveals the horror beneath the situation.

[gh-search-1]: https://github.com/search?q=%22jWnZr4u7x%21A%25D*F-%22&type=code

There are *so, so many more* users.

These keys appear *everywhere*.
They seem to often appear as JWT secrets, but other usages occur as well.
I can only hope that none of these on GitHub are security critical, since if I can see the keys, they're exposed by definition.

One occurrence specifically caught my attention (edited):

```
public static final String SECRET = "..."; // allkeysgenerator[.]com
```

What is the deal about this "allkeysgenerator"?
Is this a key generation website?
Searching the keys again [with another keyword "allkeysgenerator"][gh-search-2] gives the answer:

[gh-search-2]: https://github.com/search?q=%22PdSgVkYp3s6v9y%24B%22+allkeysgenerator&type=code

The key was generated on `hxxps://www[.]allkeysgenerator[.]com/Random/Security-Encryption-Key-Generator.aspx`.
The original site is no longer available.
However, on the Internet Archive, a snapshot of the page was still there.
A snapshot of generated keys fitting the pattern was there.
The site snapshot was not functional though.

Reading the HTML source shows that the "keys" were generated server-side.
Since the server is no longer there, that explains why the snapshot is non-functional.
Therefore, not only was the keys extremely weak, *they were generated server-side*.

(To be clear, you should *never* let some unknown remote server generate your secret keys.
"Not your keys, not your secret."
Anyone that has followed the advice to generate these keys on allkeysgenerator has been subject to two risks:

- The key itself is weak, because it is predictable.
- Even if the keys weren't weak, the server might have tracked the generated keys, and now someone else knows the keys.

Even without knowing the key weakness, it is irresponsible to recommend a site generating secret keys for users server-side.)

## A guess for the algorithm

Having shared the above and a bit extra with Lina, she found another text with longer keys.
Moreover, she made the connection of this pattern to floating point rounding, and had a candidate for the underlying algorithm.
Namely, the index of the `m`-th character of the `n`-th key is `floor(a * n + b * m + x) mod 66`, where `a` and `b` are constants, and `x` is re-rolled for every batch.

The linear function explains the regular patterns found in the data.
The value of `b` being slightly less than `34.5` would explain the occasional slips, and the parameter `a` would explain the "fault lines".

A pair of values fitting many samples is `(a, b) = (28.0707365, 34.48007)`.
For `dataset1.txt`, a fitting `x` is `65.0914`.
We can verify that this set of parameters reproduces `dataset1.txt` entirely:

```
>>> a, b = 28.0707365, 34.48007
>>> x = 65.0914
>>> gen_char = lambda n, m: charset[int(a * n + b * m + x) % 66]
>>> gen_line = lambda i: "".join(
...     gen_char(i, j) for j in range(len(data[0]))
... )
>>> generated = [gen_line(i) for i in range(len(data))]
>>> generated == data
True
```

Several other samples cannot be reproduced with a single `x`.
It is hypothesized that these were not generated as a single batch.
Since the server was no longer online by the time this was discovered, there was no way to gather more data to check.

## How insecure are these keys?

The site gives the maximum number of bits as 4096.
Evidently, it simply generates keys of 512 (which is `4096 / 8`) characters each.
How much entropy does it actually provide?

Assuming that the algorithm is correct and that `x` is uniformly random in `[0, 66]`, sampling gives...

A whopping `15.2` bits of entropy per key.

This is *terrible*.
If each character from the 66 is generated uniformly, it takes merely *3* characters to beat that in terms of security.
Literally keysmashing probably provides better security – but please don't.
The batch key generation is even worse, given that the keys are highly correlated.

## How bad is the situation?

From GitHub and web search, it appears that the most popular use for these keys are as [JWT] secrets.
This is very concerning, since these are used for authentication on the web.
Being able to obtain the server-side JWT secret could allow an adversary to, for example, gain admin access by forging a JWT token.
On YouTube, I have found at least two video tutorials on JWTs that recommend this site to generate the JWT secret.
If a developer of a production website learned from one of these videos and used one of these keys as the JWT secret, that's, *pretty bad*.

[JWT]: https://en.wikipedia.org/wiki/JSON_Web_Token

Another popular use seems to be symmetric encryption keys.
If an encrypted file uses one of these keys, it could be cracked in milliseconds or less.

Since a cryptographic key of `15.2` bits of entropy does not provide any meaningful amount of security, any user relying on these keys for security should assume that they are *already compromised*.
The keys should be replaced with locally and securely generated keys.
Depending on the situation, investigation into whether unauthorized access has occurred may be prudent.

## More about the site

According to the archived version on the Internet Archive, allkeysgenerator\[.\]com also generates other kinds of keys.
The security of the other key types is unknown.
However, it would probably be wise to assume that those are similarly insecure.

The domain allkeysgenerator\[.\]com expired on 2026-06-18 and was drop-catched by an unknown party.
As of writing, it appears to serve Russian-language advertisement unrelated to keys.
My guess is that it was simply drop-catched to serve advertisement in hope of generating ad revenue.

## Remaining questions

Since the site is down, there are some questions about allkeysgenerator\[.\]com that might never be answered.
There are also other questions that would have been more easily answered had the site still be live.

- What is the exact algorithm used?
- If Lina's theory was correct, what are the exact values of `a` and `b`, and what is the data type used?
- Are the other key generation options on the site also similarly insecure?
- How can we detect bad keys generated using this site?

## Summary

- Don't trust keys generated on someone else's machine.
- allkeysgenerator\[.\]com generated very weak "encryption" keys.
- If you use allkeysgenerator\[.\]com keys in prod, *rotate keys now*.

## Links

- Discussion on vt.social: <https://vt.social/@lina/116646751009129864>
- Lina's summary on vt.social: <https://vt.social/@lina/116651271226987494>
- dram's model: <https://codeberg.org/dramforever/pastebin/src/branch/main/predictsketchykey.py>
- Lina's model: <https://gist.github.com/hoshinolina/7630ca303bcd649b8222e9abd8920caf>

## Thanks

Thanks to Hoshino Lina ([Mastodon][lina-masto], [Website][lina-web]) for bringing this to, well, everyone's attention, and for like half of the research.

[lina-masto]: http://vt.social/@lina
[lina-web]: https://hoshinolina.net/

Thanks to these folks for review and suggestions on earlier versions of this article:

- theemathas ([GitHub](https://github.com/theemathas))
- Icenowy ([GitHub](https://github.com/Icenowy))
- Yao Zi ([GitHub](https://github.com/ziyao233))
