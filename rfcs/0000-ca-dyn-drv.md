---
feature: (fill me in with a unique ident, my_awesome_feature)
start-date: (fill me in with today's date, YYYY-MM-DD)
author: John Ericson
co-authors: (find a buddy later to help out with the RFC)
shepherd-team: (names, to be nominated and accepted by RFC steering committee)
shepherd-leader: (name to be appointed by RFC steering committee)
related-issues: https://github.com/NixOS/nix/issues?q=milestone%3A%22ca-derivations%20stabilisation%22%20state%3Aopen
---

# Summary
[summary]: #summary

Finishing, and then stabilizing, [content-addressed derivations] and [dynamic derivations].

# Motivation
[motivation]: #motivation

[Content-addressing][content-address] and [dynamic derivations][dyn-drv] have both sat around in a partial state of completion in Nix for quite some time.
Unlike other longstanding experimental features like Flakes, however, the store layer and thus these features are and will remain an important synchronization point for many implementations, on an ongoing basis.
This is because we expect --- and want --- a flourishing of different approaches to implementing builds.
And because "implementing builds" can be broken down into implementing networking, scheduling, and storage, and the approach to each can be chosen somewhat independently, one ought to be able to mix and match approaches, yielding even more combinations.
This only heightens the cross-cutting nature of these interfaces, and the need to get them right.

Because of this, it is useful to get together a few interested parties to decide on what the future should look like.
These features give a chance to rethink the core interfaces of the "store layer" of Nix (What do derivations look like? What does the binary cache look like?) in a way that will shape the ecosystem for years to come.

At the same time though, we don't want the perfect to be the enemy of the good.
We need to "ship" things to get familiarity with them, so that our final decisions can be informed from experience and not just theory alone.
Otherwise, this stuff will just sit in limbo longer.

As such, this RFC aims to propose a *roadmap* more than a final destination.
It aims to clearly lay out what already makes sense, and should be agreeable to all parties, versus what still lacks consensus, and should be the focus of further exploration.
By framing the window of debate, the hope is that we will know which areas we need more practical experience with, focus on those areas, and quickly be able to approach a final design.

Any highly technical one-off RFC is going to collect dust.
What we need instead is a *living* document that will authoritatively standardize the interface for any implementation.
An official, implementation-agnostic standard would indeed be best, but in the absence of that, we have the Nix reference manual.
The [Store chapter] in particular has been greatly expanded with details about how content addressing works.

The goal of this RFC's roadmap is to lay out what we should do next in order to answer the remaining questions, ship working implementations, and, eventually, agree on a final specification for stabilization.
With an agreed-upon process, we should be able to do all of the above successfully, and fairly quickly.

# Detailed design and roadmap
[design]: #detailed-design

## Already-made design decisions

These decisions are informed by the experience we've had in the past few years.

### Shallow traces only in the build trace

As described in the [manual][build-trace], the main *build trace* should only contain [resolved][resolution] derivations for keys.
(In the [Build Systems à la Carte] paper terminology, these are called "shallow traces".)
This ensures we have a complete small-step trace which is possible to audit, and makes avoiding various soundness issues much easier.
Shallow traces have been implemented as of Nix 2.35.

The use of shallow traces should better integrate with tools and projects like [reproducibility.nixos.social] where the aim is to track full bit-for-bit reproducibility.

### Build trace uses derivation paths

For most of CA derivations' history, the build trace used derivation hashes and not regular store paths for referring to derivations in its keys.
It is very unwieldy to introduce a second way of addressing derivations not used by the rest of Nix, and, as it turns out, it is also wholly unnecessary.

The switch back to regular derivation paths has also been implemented as of Nix 2.35.
See the [build trace entry JSON format][build-trace-entry-json], and the [`nix store build-trace`] commands.

### RPC to avoid hash rewriting

For the past few years, Nix has readily rewritten outputs for [content-addressing derivations][ca-outputs] (see [traditional post-build processing][building-traditional]).
This has worked surprisingly well in many cases, but is not sound in general without Nix understanding every on-disk format it encounters, which is not feasible if hard-coded, and too much work for now if soft-coded.

For output-to-output references this can be avoided by imperatively submitting outputs to Nix, and getting back store paths on each submission.
Derivation builders can then use those received store paths to prepare the next output however they like.

This has now been implemented as the `builder-rpc-v0` system feature, as of Nix 2.36.
The [manual][building-ipc] describes this concurrent processing via IPC, and the new [`nix store submit-output`] command.
The current implementation exposes a limited form of the Nix daemon socket to the builder.
Builders may speak the Nix daemon protocol themselves, or just use the `nix store add` and `nix store submit-output` commands.

Ease of use is an important concern since arbitrary user-written derivations would be using this protocol.
We also have a draft of a [Varlink]-based interface, an easy-to-use style of JSON RPC, in [PR #13768].

Self-references, however, are not addressed with this approach.
We can support them as an extension to the RPC protocol, but this would fundamentally work in the same way as before, with Nix rewriting self-references (though it would still not need to go back to rewriting output-to-output references).
See below for more discussion.

### Same RPC for dynamic derivations

Dynamic derivations also need RPC for the builder to use.
There is broad agreement that using the full daemon protocol is overkill and inconvenient.
Since we need an RPC protocol for content-addressing derivations, per the above, it is a natural choice to also use the same one for this.
Only one additional operation is needed, which is inserting a derivation.

The old approach had the builder submit a store object serialization for the derivation.
The new approach is for the user to just submit a derivation in [JSON format][derivation-json] (e.g. with [`nix derivation add`]).
Firstly, this is easier.
Secondly, this decouples the canonical serialization format of derivations from the RPC format.
For example, the submitted JSON (like any RPC request) doesn't need to be in some exact normal form.
Nix, when it ingests it, will compute the store path, and return that to the caller.

## Not-yet-made decisions

These decisions still need to be informed by remaining implementation work.

### Canonical derivation format / addressing of derivations

For input-addressing, it is hard/impossible to change how derivations are hashed/addressed without changing output paths.
That would be a big breaking change, and would have to be carried out as a new, opt-in sort of derivation.
For content addressing, however, the derivation addresses are just used in the build trace, which is easier to migrate.

(For example: Rewriting the build trace, with a signature scheme delegating to the original entries, doubles the size of the build trace, but the build trace is tiny. The store objects themselves (and their content-addressed paths) are not affected by this.)

As such, switching to content-addressing derivations is the perfect time to rethink the derivation format.

Decisions we might consider:

- Get rid of [ATerm]

  Eelco Visser had nice ambitions for ATerm to become a widely-used serialization format, but JSON has largely won the niche it was aiming for.
  A new derivation format should use something widely used, even if JSON is not appropriate for various reasons.

- Derivation options should be represented explicitly

  The current pattern of "stealing environment variables" (or structured attrs) is hard to use, and bad for compatibility forwards and backwards.

- Separation of concerns

  It would be nice to move some of the complexity out of the derivation format altogether.
  For example, perhaps [structured attrs] could be "desugared" away, so we are back to just caring about arbitrary files and environment variables.
  Or it would be nice for [fixed-output derivations][fixed] to just be [floating content-addressing derivations][floating] with a separate assertion step.

Since (as described above) it is much easier to migrate the build trace, we don't need to figure out all these things at once.
We can instead see content-addressing as beginning a brief period of experimentation with the derivation format, rather than working really hard to fix everything with a single "v2" and delaying everything until then.

### Build trace signature format

Even with the switch to shallow traces and derivation path keys implemented, the existing build trace format still has some other questionable decisions.
For example, separate outputs are still signed separately, even though they are all built together.
Also the signature schema is rudimentary, and not yet compatible with requirements around attribution, reproducibility-verification and remote attestation.

We should incorporate the lessons of [laut] in making a much more robust signature scheme.
A flexible signature scheme will allow us to evolve critical parts of the ecosystem over time, while hinging trust exclusively on the content-address based identity of build inputs will allow for evolution and diversification in which parties and attestation mechanisms users consider trusted.

Note: This will probably result in Nix's "build result" data structure starting to look more like the build trace, and vice-versa.

### Whither self-references

This is the biggest uncertain question, in my mind.
As discussed above, there is no way to support [self-references] for content-addressed derivation outputs without some sort of Nix-side rewriting.
And currently, Nixpkgs is full of self-references.

There are a few ways this can play out:

- We get rid of all self-references in Nixpkgs.
  The new RPC format and content-addressing works for everything.

  This would be fantastic, but it would involve significant effort on the part of Nixpkgs maintainers patching software.
  It is something that, at best, would happen slowly over a long period of time.

- We get rid of all problematic self-references in Nixpkgs.
  Content addressing is used everywhere.
  Self-reference support via rewriting is used where possible (most cases).
  In the remaining cases where it doesn't work, software is patched to not require self-references instead.

  This is more feasible, but it is still unknown how common the rewriting-defeating self-references are.

- We have many rewriting-defeating self-references, more than we can patch, and we still use input-addressing in this case.

The last case puts the least amount of work on Nixpkgs.
But it does incur a large conceptual cost in Nix.
This is because, in order to properly support input-addressing in a world where we care about trust and attestation (i.e. many of the things we want to get out of content-addressing, in addition to faster rebuilds), input-addressed paths used as inputs to content-addressing derivations represent a problematic knowledge gap about the bitwise identity of that particular input.
To close this gap, stores need to keep track of this missing information.
In that sense, we have to switch store models.
Instead of stores having a *set* of store objects, they need to have a *map*, where the store paths of store objects are not determined by the store objects themselves, but are separate freely-varying data.

I have [some design work][closure-integrity] on this front.
It is not necessarily hard to implement, but it will conceptually burden many tools in the Nix ecosystem.

(The easiest way to explain the set/map distinction is: asking "do I have this store path?" is not good enough, because that store path could correspond to many different store objects.)

It would be nice to avoid this outcome, but to actually do so, we will need more hard evidence about the prevalence of rewriting-defeating self-references in Nixpkgs.

## Next steps

For content-addressing derivations, the next main goal is to gather the evidence needed to decide on the best way forward for the self-references question above.

But note also that the design uncertainty above *only* affects content-addressing *arbitrary* derivation outputs.
Dynamic derivations do not suffer from these issues, even though they build on content-addressing:

- derivations never have self-references (this has always been true), so the problem doesn't affect them

- while derivation-producing derivations must be content-addressing (since derivations are always content-addressed), the dynamic derivations (outputs of those derivation-producing derivations) themselves could just be input-addressed.

We want to continue implementing what we know we will need now outside of Nix, namely in Hydra.
The two actually dovetail perfectly, as Hydra will also be useful for larger-scale experimental builds of Nixpkgs to gather the evidence we need.

### Hydra support

Hydra has undergone a major overhaul with a new "queue runner" implementation in Rust.
This has been in production on hydra.nixos.org since June 2026.
Now that it has landed, it is the perfect time to implement new features, atop a much easier to maintain foundation.

Hydra has had some content-addressing support for a while, and it has now been reworked for the build trace changes described above.
Content-addressing derivations are, however, not yet enabled on hydra.nixos.org.

A chief aim of the new queue runner is much more efficient handling of many concurrent build jobs.
This is fantastic timing, as the biggest uncertainty around dynamic derivations is the scalability of many more, smaller derivations.
The new queue runner also supports dynamic derivations, though like content-addressing derivations, they are not yet enabled on hydra.nixos.org.

### Evaluate self-references situation

Interested parties should support standing up Hydra builders (perhaps we can use the staging Hydra instance too) to try doing at-scale CA building of Nixpkgs.
This allows us to evaluate the self-references situation as described above to figure out which solution we should pursue.

### Evaluate dynamic derivations situation

We should nixify some infamously large projects like Chromium to see how dynamic derivations scale for the sheer number of derivations.

At the same time, Nix itself should dogfood dynamic derivations (and Hydra) for its own PR CI, to study not the sheer number of derivations but the latency for practical purposes (local dev and CI).
(The Nix team should already be dogfooding Hydra because GitHub Actions are slow and miss things.)

# Examples and Interactions
[examples-and-interactions]: #examples-and-interactions

The interactions are numerous since so many tools implement or use the Nix store layer interfaces in whole or part.
The roadmap tries to cover some of these tools and the work that needs to be done to bring up their support for the latest designs.

# Drawbacks
[drawbacks]: #drawbacks

There isn't much of a disadvantage, other than that doing the work requires time and effort.
The benefits of these architectural changes regarding security and incrementality are very strong.

# Alternatives
[alternatives]: #alternatives

The roadmap is fairly open ended already, so I find it a bit hard to think of yet more alternatives.
Of course, if anything comes up during the RFC process we can fill this section in accordingly.

# Prior art
[prior-art]: #prior-art

* The prior art is our experience with the experiment so far.

* [laut]

# Unresolved questions
[unresolved]: #unresolved-questions

The unresolved questions are explicitly part of the roadmap, since this proposal is about the process towards an only-partially-determined outcome.

# Future work
[future]: #future-work

## Build trace performance

It is possible that for performance reasons we will need to add back in some deep build traces, but this should only be done as an optional caching layer (see [#11928]).
It is deferred for now.

## Garbage collection

Very similarly, there are many possible policies one might wish to have to clean up a shallow build trace.
Many of these benefit from things like a deep build trace caching layer, to figure out which small steps are relevant to the big steps one conceptually has as GC roots.
Since there is a wide policy space --- actually it is sound to delete any individual shallow build trace entry at any time (e.g. with [`nix store build-trace delete`]) --- and since this would effectively depend on (customizable) versions of the caching logic above, this is also deferred for now.

<!-- Link references -->
[content-addressed derivations]: https://releases.nixos.org/nix/nix-2.36.0/manual/development/experimental-features.html#xp-feature-ca-derivations
[dynamic derivations]: https://releases.nixos.org/nix/nix-2.36.0/manual/development/experimental-features.html#xp-feature-dynamic-derivations
[content-address]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/store-object/content-address.html
[dyn-drv]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#dynamic
[Store chapter]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/index.html
[build-trace]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/build-trace.html
[#11928]: https://github.com/NixOS/nix/issues/11928
[PR #13768]: https://github.com/NixOS/nix/pull/13768
[Varlink]: https://varlink.org/
[laut]: https://github.com/mschwaig/laut
[reproducibility.nixos.social]: https://reproducibility.nixos.social/
[closure-integrity]: https://github.com/obsidiansystems/nix/tree/closure-integrity
[resolution]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/resolution.html
[self-references]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/store-object/content-address.html#self-references
[ca-outputs]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/content-address.html
[fixed]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/content-address.html#fixed
[floating]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/content-address.html#floating
[structured attrs]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#structured-attrs
[derivation-json]: https://releases.nixos.org/nix/nix-2.36.0/manual/protocols/json/derivation/index.html
[build-trace-entry-json]: https://releases.nixos.org/nix/nix-2.36.0/manual/protocols/json/build-trace-entry.html
[`nix derivation add`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-derivation-add.html
[`nix store build-trace`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-build-trace.html
[`nix store build-trace delete`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-build-trace-delete.html
[building-traditional]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/building.html#traditional-post-build-processing
[building-ipc]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/building.html#concurrent-processing-via-ipc
[`nix store submit-output`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-submit-output.html
[Build Systems à la Carte]: https://dl.acm.org/doi/10.1145/3236774
[ATerm]: https://releases.nixos.org/nix/nix-2.36.0/manual/protocols/derivation-aterm.html
