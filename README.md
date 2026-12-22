# romij

DNS record summary tool: romij is a little TypeScript program that gathers up glue details from your zone data, printing text stable enough to check into git and compare.

romij reports on glue in DNS data and is implemented with TypeScript.


## Elsewhere

- the gomyx/romij project carries its releases and a wiki

## Why it exists

This can appear long settled. Far from it: because caching resolvers hold on to a lifetime value, a shorter one only bites once the previous period has run out, and a name written without its final dot may have a default domain glued onto the end.

## Invocation

```sh
cd romij && npm pack && npm i -g ./romij-0.1.0.tgz
```

To call it programmatically:

```ts
npx --yes romij zone.db
```

Expect 0 from a clean run, 1 when something is listed, and 2 when the data cannot be parsed from disk.

## Problems it reports

- A text record over 255 bytes travels as multiple character strings.
- Where a CNAME lives, no sibling record of another kind may sit.
- Evaluating sender policy may consume no more than ten DNS queries.
- A star entry is bypassed for any name already holding some different record type.

## Installation

```sh
import * as romij from "romij";

const status = romij.run(["zone.db", "--format", "ndjson"]);
process.exit(status);
```

The source is one file that depends on nothing external. Node 20 is the oldest supported runtime.

## Command switches

| Option | Behaviour |
|---|---|
| `--write` | store a mended version beside the input as <input>.fixed |
| `--silent` | say nothing and communicate through the status |
| `--fail-fast` | cut the run short at the first issue |
| `--format ndjson` | print every issue as a separate JSON line |

## Current shortcomings

Everyday syntax is handled; anything rarer is marked as unrecognised.

## Contributing

When the output looks wrong, send me the zone data that produced it, which is enough to work from.

## Background on zone data

Resolvers keep an answer until its old TTL expires, so cutting the number does nothing right away. A fully qualified name ends in a dot, and lacking one, the resolver suffix can get appended. Long TXT values are chopped into pieces of at most 255 bytes. An alias record must be alone at its owner name. The SPF specification caps lookups during a check at ten. Wildcards never answer for a name that exists with another type.

## What the report looks like

```
romij says ok for rr 1: resolvers keep an answer until its old TTL expires, so cutting the number does nothing right away
romij says mend for rr 2: A fully qualified name ends in a dot, and lacking one, the resolver suffix can get appended
romij says mend for rr 3: long TXT values are chopped into pieces of at most 255 bytes
romij says aside for rr 4: an alias record must be alone at its owner name
romij says aside for rr 5: the SPF specification caps lookups during a check at ten
romij says aside for rr 6: wildcards never answer for a name that exists with another type
```

## Verification

A saved sample accompanies each rule together with the output it ought to yield, and the two are compared exactly. Once a fault is fixed, a sample capturing it is added.

## Design decisions

Everything is chosen on the command line because no settings file is read. The starting posture is severe and switches soften it. Output keeps one dependable order across runs.

## Release notes

- The initial tag was v0.1.0.

## Boundaries

The job of romij begins and ends with summarising glue in DNS zones. Format conversion and unrelated repairs belong to different programs, which keeps this report short and unsurprising.
