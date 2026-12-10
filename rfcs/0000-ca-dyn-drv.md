---
feature: ca-dyn-drv
start-date: (fill me in with today's date, YYYY-MM-DD)
author: John Ericson (@Ericson2314)
co-authors: (find a buddy later to help out with the RFC)
shepherd-team: (names, to be nominated and accepted by RFC steering committee)
shepherd-leader: (name to be appointed by RFC steering committee)
related-issues:
  - "[`ca-derivations` stabilisation milestone](https://github.com/NixOS/nix/milestone/35)"
  - "[`dynamic-derivations` stabilisation milestone](https://github.com/NixOS/nix/milestone/39)"
---

# Summary
[summary]: #summary

Finish, and then stabilize and standardize, [content-addressing][content-addressing derivations] and [dynamic][dynamic derivations] derivations.
The core concepts of both are now sound; what remains is polishing exact formats and protocols, and deciding how much to bundle with other changes to the same interfaces.
This RFC lays out a roadmap for doing so: which decisions I believe are settled, which are still open, and how we will gather the experience needed to make them.

# Motivation
[motivation]: #motivation

[Content-addressing][content-address] and [dynamic derivations][dyn-drv] have the potential to revolutionize Nix like few other changes in Nix's history.
The opportunities are especially noticeable when using Nix for software development.
Full Nix builds become useful for a far larger portion of work, and the pain points of juggling dev shells and other build systems inside those are dispensed with entirely.
Even on the distribution side (like Nixpkgs) where new versions are less frequent, longstanding problems like upgrading shared-object dependencies without rebuilding everything downstream or "cheating" the Nix sandboxing and caching model finally come within reach.

That said, as long-time Nix community members know, these experimental features have both sat around in a partial state of completion in Nix for quite some time.
For those following along more closely, the ecosystem around them has been making some solid strides, with new language-integration adaptations.
But for those looking on more from afar, it can be unclear what the progress is, what is left, and, especially, when they will become stable.

The short answer here is that I believe the *essence* of both features is now ready --- the concepts are sound, and Nix's implementation works broadly in the way I want it to.
It's rather the polish that goes into a standard --- exact file formats, and protocols --- that remains.
Similarly, there is a broad question about how much these features should be stabilized in isolation, versus how much they should be bundled with other modernizations affecting the same core interfaces.
On one hand, there is avoiding churn in interfaces that have, until now, been quite stable.
On the other hand, there is the dreaded [second-system effect](https://en.wikipedia.org/wiki/Second-system_effect).

I am very deliberate with store layer stabilizations.
The concepts that make up Nix's store layer are and will remain an important synchronization point for many implementations, on an ongoing basis.
We expect --- and want --- a flourishing of different approaches to implementing builds.
And because "implementing builds" can be broken down into implementing networking, scheduling, and storage, and the approach to each can be chosen somewhat independently, one ought to be able to mix and match approaches, yielding even more combinations.
With all these possible implementations in whole or part, I very strongly feel the need to get store-layer concepts right.[^flakes]

[^flakes]: In contrast to store layer features, I have trouble imagining higher-level features like Flakes being implemented in multiple, vastly different ways.

Because of all this, it is useful to get interested parties together to decide on what the future should look like.
At this point, this RFC aims to propose a *roadmap* more than a final destination.
It aims to clearly lay out what already makes sense, and should be agreeable to all parties, versus what still lacks consensus, and should be the focus of further exploration.
By establishing an initial agenda, the hope is that we will know which areas we need more practical experience with, focus on those areas, and more quickly be able to approach a final design.

Any highly technical one-off RFC is going to collect dust.
What we need instead is a *living* document that will authoritatively standardize the interface for any implementation.
An official, implementation-agnostic standard would indeed be best.
In the absence of that, we have the Nix reference manual, especially the relatively new [Store chapter], in which I have strived to describe just interface concepts, and not inconsequential implementation details that another Nix implementation may well choose to do differently.
In particular, the Store chapter has been greatly expanded with details about how content addressing works.
The manual also documents the [binary cache format][binary cache], including how build traces are uploaded, and the [environment of the builder process][builder-env], i.e. how derivations are built.
This means other implementations know what to upload, and what builders can expect.

The roadmap lays out what we should do next in order to answer the remaining questions, ship working implementations, and, eventually, agree on a final specification for stabilization.
With an agreed-upon process, we should be able to do all of the above successfully, and fairly quickly.

# Detailed design and roadmap
[design]: #detailed-design

## Already-made design decisions

These decisions are informed by the experience we've had in the past few years.
Of course, the RFC process is a chance to revisit all decisions including these, but I expect them to be relatively uncontroversial.

### Shallow traces only in the build trace

As described in the [manual][build-trace], the main *build trace* should only contain [resolved][resolution] derivations for keys.
(In the [Build Systems à la Carte] paper terminology, these are called "shallow traces".)
This ensures we have a complete small-step trace which is possible to audit, and makes avoiding various soundness issues much easier.
Shallow traces have been implemented as of Nix 2.35.

The use of shallow traces should better integrate with tools and projects like [reproducibility.nixos.social] where the aim is to track full bit-for-bit reproducibility.

For reasons of efficiency, implementations may wish to experiment with a build trace containing "deep traces" (again per [Build Systems à la Carte]) derived from the shallow ones.
The manual also mentions such a [derived build trace] as a *possible* implementation strategy, not to be precluded by the design.
However, no implementation should have what we might call "underived" deep build traces that cannot be justified in terms of underlying shallow ones, because this undermines security and legibility --- a deep build trace is the result of multiple builds, and the validity of each of those underlying builds is fundamentally an independent fact that should be signed or otherwise vouched for independently.

Because I am against "underived" deep build traces, it is my view that experiments with [derived build traces] should not block stabilization of shallow build traces.
If we want, we can return to standardizing [derived build trace] across implementations in the future.

### Build trace uses regular derivation store paths

For most of content-addressing derivations' history, the build trace used derivation hashes and not regular store paths for referring to derivations in its keys.
The switch back to regular derivation paths has also been implemented as of Nix 2.35.
See the [build trace entry JSON format][build-trace-entry-json], how build traces are laid out in the [binary cache], and the [`nix store build-trace`] commands.

It is very unwieldy to introduce a second way of addressing derivations not used by the rest of Nix, and, as it turns out, it is also wholly unnecessary.
They perpetuated the use of the "hash modulo" algorithm (now called [derivation masking] in the manual) that was always overcomplicated and due for replacement.
They are unnecessary because derivation [resolution], already in use for the shallow build trace as described above, normalizes derivations in a way such that masking-equivalent derivations are normalized to the *same* derivation.
At that point, there is nothing to be gained by further masking.

That said, note that it is possible that the hash truncation involved with store paths is foolhardy for security purposes.
(E.g. it may be, now or someday, too easy to compute an alternative derivation which has the same derivation hash.)
This will be discussed [below][store-path-security].
Using regular derivation store paths is thus decided for now, but may be revisited in a later round of standardization.

### RPC to avoid hash rewriting

For the past few years, Nix has readily rewritten outputs for [content-addressing derivations][ca-outputs] (see [traditional post-build processing][building-traditional]).
This has worked surprisingly well in many cases, but is not sound in general without Nix understanding every on-disk format it encounters, which is not feasible if hard-coded, and too much work for now if soft-coded.

For output-to-output references this can be avoided by imperatively submitting outputs to Nix, and getting back store paths on each submission.
Derivation builders can then use those received store paths to prepare the next output however they like.

This has now been implemented as the `builder-rpc-v0` system feature, as of Nix 2.36.
The [manual][building-ipc] describes this concurrent processing via IPC, and the new [`nix store submit-output`] command.
The current implementation exposes a limited form of the Nix daemon socket to the builder.
Builders may speak the Nix daemon protocol themselves, or just use the `nix store add` and `nix store submit-output` commands.

Self-references, however, are not addressed with this approach.
We can support them as an extension to the RPC protocol, but this would fundamentally work in the same way as before, with Nix rewriting self-references (though it would still not need to go back to rewriting output-to-output references).
See [below][whither-self-references] for more discussion.

### Same RPC mechanism for dynamic derivations too

Dynamic derivations also need RPC for the builder to use.
There is broad agreement that using the full daemon protocol is overkill and inconvenient.
Since we need an RPC protocol for content-addressing derivations, per the above, it is a natural choice to also use the same one for this.
Only one additional operation is needed, which is inserting a derivation.

The exact form this RPC protocol takes, however, is yet to be determined.
This will be discussed [below][exact-rpc-format].

## Not-yet-made decisions

These decisions are still open, and need to be informed by remaining implementation work, practical experience, or the judgment of the RFC shepherds.

### Canonical derivation format / addressing of derivations

For input-addressing, it is hard/impossible to change how derivations are hashed/addressed without changing output paths.
That would be a big breaking change, and would have to be carried out as a new, opt-in sort of derivation.
For content addressing, however, the derivation addresses are just used in the build trace, which is easier to migrate.

(For example: Rewriting the build trace, with a signature scheme delegating to the original entries, doubles the size of the build trace, but the build trace is tiny. The store objects themselves (and their content-addressed paths) are not affected by this.)

As such, switching to content-addressing derivations is the perfect time to rethink the derivation format.

Decisions we might consider:

- **Get rid of placeholders**

  Currently, Nix assigns certain strings like `/1inv3d176afb59ca0vj3znjjhzmkswgxrkmc27vic06g1b2c8k1a` (the placeholder for an output named `bad`) special meaning: they are [placeholders] for inputs' store paths, or the derivation's own outputs' store paths, and are substituted once those store paths are known.
  The problem is that since these are regular strings in the derivation, they can be surreptitiously created, e.g. by expressions like `"/1inv3d176afb59ca0vj3" + "znjjhzmkswgxrkmc27vic06g1b2c8k1a"` in the Nix language.
  (They are also hard for humans and other tools to recognize; see [#12361].)
  The derivation format (and internal data structures) should instead be explicit about placeholders vs. uninterpreted strings, so this sort of "injection" isn't possible.

- **Get rid of [ATerm]**

  Eelco Visser had nice ambitions for ATerm to become a widely-used serialization format, but JSON has largely won the niche it was aiming for.
  A new derivation format should use something widely used, even if JSON is not appropriate for various reasons.

- **Derivation options should be represented explicitly**

  The current pattern of [options][derivation-options] "stealing" [environment variables][derivation-env] (or [structured attrs]) is hard to use, and bad for compatibility forwards and backwards.
  If options are separated from the environment variables, then we can safely add new options without changing the meaning of existing derivations.

- **Separation of concerns**

  It would be nice to move some of the complexity out of the derivation format altogether.
  For example, perhaps [structured attrs] could be "desugared" away, so we are back to just caring about arbitrary files and environment variables.
  Or it would be nice for [fixed-output derivations][fixed] to just be [floating content-addressing derivations][floating] with a separate assertion step.

- **Next-generation input-addressing**

  If we decide (as posed [below][whither-self-references]) that we need to continue to support input-addressing for the sake of self-references, it will also be good to make the above improvements for input-addressed derivations too.
  In addition, per [#9259], it would be good to drop derivation [masking], and instead reuse content-addressing's own derivation [resolution], for a simpler (easier verification, safe remote building without sending entire build closures) and better (more cache hits) version of input-addressing.
  Per [#10780] (draft implementation in [PR #16285]), there is other metadata that we might wish to put with a derivation that we wouldn't want to affect input addresses, either.

  At this point, the urgency of allowing today's legacy derivations to be downstream of floating content-addressing derivations is also lost, so we can simply require that only v2 input-addressing can be [deferred].
  We can also drop the `Deferred: ` `.narinfo` field and exclusively use the build trace for tracking input-addressed derivations too, which may be useful for more advanced security features than what today's `.narinfo` signatures provide.

Since (as described above) it is much easier to migrate the build trace, we don't need to figure out all these things at once.
We can instead see content-addressing as beginning a brief period of experimentation with the derivation format, rather than working really hard to fix everything with a single "v2" and delaying everything until then.
[PR #16884] is a sketch of one possible such "version 2" approach, doing everything (except getting rid of [ATerm]) all in one big messy go.
On the other hand, the RFC shepherds may in fact decide that any change at all is disruptive enough that everything should, in fact, be considered together.
This RFC is open to both approaches.

### Build trace and signature format

Even with the switch to shallow traces and derivation path keys implemented, the existing build trace format still has some other questionable decisions.
Here are some example problems:

- Today, separate outputs are still signed separately, even though they are all built together.

- The signature schema is rudimentary, and not yet compatible with requirements around attribution, reproducibility-verification and remote attestation.

- Build trace entries point to store objects by mere store path.
  But mere store paths allow referring to non-content-addressed objects, which is bogus.
  Store paths should not be considered secure in general because their digest part is truncated from the original hashes.

- While it is a property of Nix that store paths of different "vintages" (builds, substituters) can be mixed, for securing builds we should want to know the exact *closures* that were used to perform a build, not just, shallowly, the derivation and root store objects of each output.
  We will probably want to checksum entire closures, of the (resolved) derivation and each output, in order to fix this information.
  See [closure-integrity] for further details.

We should incorporate the lessons of [laut] in making a much more robust signature scheme.
A flexible signature scheme will allow us to evolve critical parts of the ecosystem over time, while hinging trust exclusively on the content-address based identity of build inputs will allow for evolution and diversification in which parties and attestation mechanisms users consider trusted.

Note: This will probably result in Nix's `BuildResult` and `Realisation` (old name for build trace entry) data structures converging.

#### Security of store paths to refer to derivations

As discussed above, store paths may not securely refer to a specific derivation.
We do not want signatures to be ambiguous as to the information they refer to.

- One simple solution is to keep using derivations' store paths in the build trace's keys, for convenience, but make sure we also include the raw (resolved) derivation itself along with those store paths, and make sure that the signature also includes the raw derivation in full.
  This ensures that two different derivations that (regrettably) share a store path will (thankfully) still not both validate the same signature.

- Another more comprehensive solution is to try to stop using store paths completely for derivations.
  It is possible to do this while still using them for other store objects, since the `.drv` suffix (also statically computable for [deriving paths]) already distinguishes store paths that do and don't reference derivations.
  This can be thought of as "defense in depth" against implementation bugs where the signatures were being improperly checked, or other cases of store paths alone being used to refer to derivations without pinning down which derivation is being referred to.

  This is a larger change that is probably best to leave for a later round of stabilization/standardization.

### Whither self-references

As discussed above, there is no way to support [self-references] for content-addressed derivation outputs without some sort of Nix-side rewriting.
And currently, Nixpkgs is full of self-references.

There are a few ways this can play out:

- We get rid of all self-references in Nixpkgs:

  The new RPC mechanism and content-addressing work for everything.

  This would be fantastic, but it would involve significant effort on the part of Nixpkgs maintainers patching software.
  It is something that, at best, would happen slowly over a long period of time.

- We get rid of all problematic self-references in Nixpkgs:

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

### Exact RPC format

Ease of use is an important concern since arbitrary user-written derivations would be using this protocol.
The current, experimental RPC protocol, [`builder-rpc-v0`][building-ipc], is actually just a variation of the daemon protocol, disallowing most operations.
(This was decided during code review in order to consider the core concepts without surface-level changes, first.)
Many parties, however, have expressed an opinion that the full daemon protocol is cumbersome and hard to evolve.
The question is whether `builder-rpc-v0` is sufficiently different and constrained to avoid those problems.

We could convert it instead to another format, for example.
One option is Varlink, an easy-to-use style of JSON RPC commonly used by systemd and also [proposed for Nixpkgs's own `switch to configuration-ng`](https://discourse.nixos.org/t/rfc-varlink-api-for-switch-to-configuration-ng/79792).
We have encountered an issue where derivations support bytestrings that are invalid as Unicode, but JSON does not.
Using Varlink would either mean not supporting creating those derivations dynamically, or extending JSON with non-standard `\x...` escape sequences.
We had an earlier draft of a [Varlink]-based format in [PR #13768].
(The aforementioned Unicode issue led the Nix team to pause work on Varlink.)
We could revive that on top of the current extant information, if the RFC shepherds indicated this was the preferred direction after all.

Currently, with both the daemon protocol and `builder-rpc-v0`, a derivation is submitted via its store object serialization for the derivation.
We probably instead want to decouple the canonical serialization format of derivations from the RPC format to give more migration flexibility.
For example, in the case of a Varlink RPC protocol, the submitted [JSON for a derivation][derivation-json] (like any Varlink RPC request) doesn't need to be in some exact normal form.
As today, Nix, when it ingests it, will compute the store path, and return that to the caller.

## Next steps

For content-addressing derivations, the next main goal is to gather the evidence needed to decide on the best way forward for these questions.
The self-references question above, and signature format questions, are especially relevant.

But note also that the self-references question *only* affects content-addressing *arbitrary* derivation outputs.
Dynamic derivations do not suffer from this issue, even though they build on content-addressing:

- derivations never have self-references (this has always been true), so the problem doesn't affect them

- while derivation-producing derivations must be content-addressing (since derivations are always content-addressed), the dynamic derivations (outputs of those derivation-producing derivations) themselves could just be input-addressed.

Much of what we know we will need outside of Nix has now been implemented in Hydra.
This dovetails perfectly, as Hydra will also be useful for larger-scale experimental builds of Nixpkgs to gather the evidence we need.

### Hydra support

Hydra has undergone a major overhaul with a new "queue runner" implementation in Rust.
This has been in production on hydra.nixos.org since June 2026.
It has been providing a much easier-to-maintain foundation for implementing new features.

Hydra has had some content-addressing support for a while, and it has now been reworked for the build trace changes described above.
Content-addressing derivations are, however, not yet enabled on hydra.nixos.org.

A chief aim of the new queue runner is much more efficient handling of many concurrent build jobs.
This is fantastic timing, as the biggest uncertainty around dynamic derivations is the scalability of many more, smaller derivations.
The new queue runner also supports dynamic derivations, though like content-addressing derivations, they are not yet enabled on hydra.nixos.org.

### Evaluate self-references situation

Interested parties should support standing up Hydra builders (perhaps we can use the staging Hydra instance too) to try doing at-scale content-addressing builds of Nixpkgs.
This allows us to evaluate the self-references situation as described above to figure out which solution we should pursue.

### Evaluate dynamic derivations situation

We should nixify some infamously large projects like Chromium to see how dynamic derivations scale for the sheer number of derivations.

At the same time, Nix itself should dogfood dynamic derivations (and Hydra) for its own PR CI, to study not the sheer number of derivations but the latency for practical purposes (local dev and CI).
(The Nix team should already be dogfooding Hydra because GitHub Actions are slow and miss things.)

# Examples and Interactions
[examples-and-interactions]: #examples-and-interactions

The interactions are numerous since so many tools implement or use the Nix store layer interfaces in whole or part.
The roadmap covers Hydra in detail.
Other tools affected include alternative Nix implementations, binary cache servers, and remote builders, which would need to support the build trace (including in the [binary cache]), the builder RPC, and any new derivation format.

# Drawbacks
[drawbacks]: #drawbacks

The main costs are the time and effort to do the work, and the churn for other implementations and tools in interfaces that have, until now, been quite stable.
To reduce churn, it is tempting to bundle many other changes into the same stabilization, but that conversely risks getting nothing done at all.

# Alternatives
[alternatives]: #alternatives

The roadmap is fairly open ended already, so I find it a bit hard to think of yet more alternatives.
Of course, if anything comes up during the RFC process we can fill this section in accordingly.

# Prior art
[prior-art]: #prior-art

* Our experience with the experimental features so far.

* [laut], for signatures and attestation of builds.

* [Build Systems à la Carte], for the terminology of shallow and deep traces.

# Unresolved questions
[unresolved]: #unresolved-questions

The unresolved questions are explicitly part of the roadmap, since this proposal is about the process towards an only-partially-determined outcome.
See [Not-yet-made decisions][not-yet-made-decisions].
Any decision that the shepherd team wishes to punt on prior to stabilization can then be moved (or added, if it is new) to this section.

# Future work
[future]: #future-work

## Build trace performance

As described [above][shallow-traces], deep build traces may be added back for performance reasons, but only as an optional caching layer derived from the shallow ones (see [#11928]).
It is deferred for now.

## Garbage collection

Currently there is no garbage collection for build trace entries.
This is because the "shallow" build trace design means that it is safe to delete or not delete any build trace entry (e.g. with [`nix store build-trace delete`]).
There are no hard references between entries, or between store objects and build trace entries, and the trustworthiness and relevance of any entry can be decided completely independently from that of any other entry.

The interaction between entries is instead in terms of what deep entries are *derivable*.
A practical version of GC --- again not for correctness, but for convenience --- will want to garbage collect entries based on something like whether any of the possible-to-derive or previously-derived deep build trace entries (currently an ephemeral memoization) would be lost.
This, however, will require the implementation of a persistent [derived build trace], which as described earlier is something that should not block stabilization.
Since there is a wide policy space, and since this would effectively depend on (customizable) versions of the caching logic above, this is also deferred for now.

<!-- Link references -->
[content-addressing derivations]: https://releases.nixos.org/nix/nix-2.36.0/manual/development/experimental-features.html#xp-feature-ca-derivations
[dynamic derivations]: https://releases.nixos.org/nix/nix-2.36.0/manual/development/experimental-features.html#xp-feature-dynamic-derivations
[content-address]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/store-object/content-address.html
[dyn-drv]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#dynamic
[Store chapter]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/index.html
[build-trace]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/build-trace.html
[#11928]: https://github.com/NixOS/nix/issues/11928
[PR #13768]: https://github.com/NixOS/nix/pull/13768
[PR #16884]: https://github.com/NixOS/nix/pull/16884
[PR #16285]: https://github.com/NixOS/nix/pull/16285
[#10780]: https://github.com/NixOS/nix/issues/10780
[#9259]: https://github.com/NixOS/nix/issues/9259
[#12361]: https://github.com/NixOS/nix/issues/12361
[placeholders]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#placeholders
[store-path-security]: #security-of-store-paths-to-refer-to-derivations
[whither-self-references]: #whither-self-references
[exact-rpc-format]: #exact-rpc-format
[not-yet-made-decisions]: #not-yet-made-decisions
[shallow-traces]: #shallow-traces-only-in-the-build-trace
[derivation masking]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/input-address.html#input-masked-drv
[masking]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/input-address.html#input-masked-drv
[deferred]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/outputs/input-address.html#deferred
[derived build trace]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/build-trace.html#derived
[derived build traces]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/build-trace.html#derived
[deriving paths]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#deriving-path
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
[`nix store build-trace`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-build-trace.html
[`nix store build-trace delete`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-build-trace-delete.html
[binary cache]: https://releases.nixos.org/nix/nix-2.36.0/manual/protocols/binary-cache/index.html
[builder-env]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/building.html#environment-of-the-builder-process
[derivation-options]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#options
[derivation-env]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/derivation/index.html#env
[building-traditional]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/building.html#traditional-post-build-processing
[building-ipc]: https://releases.nixos.org/nix/nix-2.36.0/manual/store/building.html#concurrent-processing-via-ipc
[`nix store submit-output`]: https://releases.nixos.org/nix/nix-2.36.0/manual/command-ref/new-cli/nix3-store-submit-output.html
[Build Systems à la Carte]: https://dl.acm.org/doi/10.1145/3236774
[ATerm]: https://releases.nixos.org/nix/nix-2.36.0/manual/protocols/derivation-aterm.html
