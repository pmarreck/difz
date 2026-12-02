# Build provenance

The build revision is `rN-abcdef`, independent of the product version. The suffix
comes from the built commit. N counts every commit reachable from the selected
base on the recorded primary branch's first-parent history. Dirty state remains
separate. Git history belongs to the Git-aware collector; pure Nix validation
cannot independently reconstruct or authenticate that graph.

## Source-bound consumer checkpoint, 2026-11-25

Difz declares the nonflake `build-provenance` input, containing `record.json`.
Its in-repository default explicitly reports unavailable provenance. The exact
regular `.mechatron-prime/build-provenance` marker opts into the CI handoff
prototype; it does not activate a service or authorize a release.

The pure validator checks schema and field completeness, full commit/base/tip
identities, positive integer count, revision consistency and a separate boolean
dirty flag. It requires the supplied source NAR to equal the actual root NAR.
When Nix provides a root Git revision, that must match too. A caller requesting
clean release provenance rejects both unavailable and dirty records. Mechanical
field/type/omission controls, separate dirty/release controls and SHA-1/SHA-256
identity cases execute with the required build-wrapper Nix evaluation.

Every packages/checks/devShells output validates the handoff before its value is
evaluated. Output names remain available first, avoiding recursion through Nix's
later-attached `self.narHash` metadata. The initial candidate validated only the
metadata output; an actual-production-target negative test caught that a bad
record could otherwise be ignored. The same test fails before this correction
and passes afterward.

The complete entry point also tests the actual immutable flake snapshot. An
external synthetic metadata input is passed with `--no-write-lock-file` to both
a production target and the build-wrapper check. Correct metadata is preserved;
wrong source hash, inconsistent revision and missing record each reject both
targets. The root NAR and source lockfile remain unchanged. These are pure Nix
preparation checks, with owned temporary metadata; no product publication or
runtime filesystem adapter is executed by this fixture.

Complete `./test` passed in 159.40 seconds: 18.26 seconds of Nix preparation and
checks, then 141.14 seconds of host admission/setup/execution. All required Linux
native, ABI, CLI, standalone and Windows cross-build checks passed. Fresh file
and structure growth took 25.23 and 40.96 seconds; sampling and acceptance policy
are unchanged. The five-second execution budget remains exceeded.

## Compiled identity and SDK checkpoint, 2026-11-25

Both frontends compile `BUILD` and `DIRTY` into their single-line `--about`
identity. Uncaptured builds explicitly report `BUILD=unavailable DIRTY=unknown`.
Original native products, all four Windows cross products, the reusable zstdz
SDK, and optimized/Debug Rust libraries and frontends retain the same canonical
record in `nix-support/build-provenance.json`. The Rust library checks its SDK
record, and the separately built frontend checks the complete packaged library
record before linking. Its negative control changes only provenance while
keeping the target, archive and bindings valid.

Publication requires the manifest even for foreign products, whose executables
are not invoked. Native verification compares the compiled fields with that
manifest under contradictory environment variables. Missing, malformed and
mismatched metadata are rejected with other product prerequisites intact. The
shared CLI suite requires both fields and verifies that runtime environment
variables cannot change the identity. The new check first rejected an old
unstamped product, then passed against the stamped products.

Complete `./test` passed in 494.21 seconds: 236.94 seconds for Nix preparation
and checks, then 257.27 seconds including host admission and execution. Both
94-case CLI suites, required Linux native and ABI fixtures, standalone controls
and all four Windows cross products passed. File growth took 27.36 seconds and
structure growth 42.30 seconds, retaining every declared size, operation, core
scope and acceptance bound. These remain unbaselined measurements; the complete
execution feedback budget remains exceeded.

A separate bounded compilation check supplied a source-bound available dirty
record (`r201-125da0`) for this development snapshot. Both backends and both
profiles passed the publication verifier, and their manifests plus the reusable
SDK manifest matched the captured full JSON record exactly. This complements
the complete suite's unavailable-provenance case; it is not a clean release or
an activated CI attestation.

## Local capture and release preparation

`./build` captures the complete Git history context before invoking the pure
build. It selects the closest ancestor on the recorded `yolo` first-parent
history, counts that base's full ancestry, and checks the full source commit
against Nix metadata. A clean capture requires the Git export to match the
actual source NAR. Tracked changes remain a separate dirty flag; excluded
untracked envelopes do not change the built source. Shallow history, grafts,
submodules, missing primary history and source disagreements report unavailable
provenance. The collector disables ambient Git overrides and lazy fetching.

The wrapper builds from the captured immutable source path with an external
metadata input and no lockfile writes. Before publishing any product, it
compares the entire retained record with the capture and rechecks source
identity, including its full commit. A commit change with identical source
bytes still aborts publication. Existing transactional rollback and GC roots
remain required.

`./build --for-release` first evaluates `releaseProvenance` from that exact
source and input. This rejects unavailable and dirty captures before building
or publishing. It prepares products; it does not publish a tagged release.
Plain optimized builds can still report unavailable provenance explicitly.
Retain the full manifest when rebuilding an archived or detached source;
the display prefix alone does not identify a source uniquely.

Required controls use real Git graphs and private-store Nix snapshots, including
merged ancestry, a topic behind a later primary tip, excluded untracked files,
dirty state, stale snapshots, same-tree commit changes, hostile Git environment,
and shallow or wrong-NAR inputs. Actual-flake controls verify the clean release
guard and reject dirty/unavailable records. The publication fixture separately
rejects mismatched captures and both content and commit changes while preserving
the previous product. The complete combined `./test` passed in 292.51 seconds:
195.46 seconds for Nix preparation/checks and 97.05 seconds including host
admission/execution. Both 94-case CLI suites and every required native, ABI,
standalone and Windows cross check passed. File growth took 33.92 seconds and
structure growth 43.59 seconds; sampling, bounds and unbaselined status remain
unchanged. The feedback budget remains exceeded.

Commit `f051e6c4fa1a832c051c88c349dfa39bff43c219` was pushed and independently
matched against the fetched remote branch. Its exact CI run passed in 36
seconds. A subsequent capture from that clean committed source produced
`r202-f051e6`, count 202, with the same commit as source, primary tip and base.
The actual release guard accepted the record. Bounded Nix builds of both
optimized backends retained that exact full record and passed native identity
verification with `DIRTY=false`, including contradictory runtime variables.
These controls cover available clean, available dirty and unavailable builds.

## Infrastructure integration

A validated JSON record alone is not an independent Git-history proof or a
release attestation. The local Git-aware collector supplies that graph context;
the CI handoff remains a separately reviewed integration.

The infrastructure prototype initially supports authenticated primary-branch
pushes: tip and base equal the built commit, with complete ancestry fetched and
its Git export independently compared with the actual Nix-prefetched source.
Missing history, submodules and export mismatches fail closed. The same immutable
record input is retained for all targets, evaluated from the compared source
path; Git-only `self.rev` is therefore optional. Initial topic capture and private
Git fetch are outside that prototype's scope. Existing immutable records can be
replayed while their commit and history remain obtainable.

Infrastructure activation and end-to-end exact-commit CI evidence remain
pending. Independent review reproduced destination-symlink publication, missing
runtime tools, inherited controller leases and a masked shallow-history control.
All four repairs passed independent tests against an immutable candidate.
The later candidate eliminates persistent per-job input GC roots. Every Nix
client receives the same hash-constrained metadata input and a full-commit
source reference constrained by its source NAR. Independent private-daemon
tests confirm active source/input retention through controller death and
garbage collection, followed by reclamation after completion. A separate
private-mount test confirms exact input transfer from a client-only namespace.
Untrusted local-only dispatch passed paired foreign-builder and native controls;
this does not qualify remote execution of the opt-in profile.

A durable per-lane hold now preserves the claim after a hard kill or failed
cleanup. Independent confined fixtures pass repeated starts without new
preparation, peer execution of unrelated work, signal handling, symlink refusal,
manual resolution and a reproduced hold-publication/peer-lease race. A further
runtime inventory exposed an existing undeclared `find` dependency; the
infrastructure owner added it and a dependency-omission control, with complete
candidate Nix checks passing. Exact packaged integration is still pending.

Installed boot-cleanup rules passed independent disposable-root controls for
current versus old boot state, omission of the current-boot guard, repeated
cleanup and preservation of unrelated files. The first proposed fixture used
hyphenated boot IDs and was corrected to systemd's normalized representation.
This is evidence about those rules, not a live service-lifecycle result.

The infrastructure owner is completing a kernel-enforced preparation scratch
ceiling and actionable hold status/manual resolution. The project reviewer must
qualify that exact combined candidate before activation and collect actual
exact-commit CI provenance afterward. Service activation remains on hold; no
service, fleet setting or resource limit changed during these experiments.
macOS enforcement and Windows execution boundaries remain separate dependencies.
The owner approved emulation where ARM64 hardware is unavailable; that decision
and the Linux work are recorded in [the port context](rust-port.md).

The combined bounded candidate now passes independent confined retests of
actual worker interruption while its real preparer is stalled at Git fetch.
Both lanes retain the hold and claim without allocating a second workspace;
unrelated peer work succeeds. The old preparation exits by its deadline,
including its detached descendant. Manual resolution of the exact test-owned
hold permits a successful real collector retry. Separate controls exercise
oversize Git history, device scratch escape, bounded record/diagnostic transfer
and cancellation. A reproduced hold-status defect is repaired: an inaccessible
lane fails with empty stdout, with accessible positive controls before and after.
Fake Nix and local Git transport in the lifecycle fixture remain explicit limits.

The current committed difz source also fits the proposed 63 MiB temporary plus
1 MiB device scratch boundary. Real capture and byte-identical replay agree
with independently fetched source metadata and a complete history count of 205
at `2b7dc17`. This supports an initial difz-only opt-in, not general compatibility
with arbitrary repository sizes. The reviewed integration must still pass its
complete suite and host-candidate review before authorized activation and actual
CI provenance qualification. No service or virtual machine was started.

The reconciled infrastructure candidate additionally passes independent tests
against its actual Nix-packaged control, including drain refusal statuses,
shared-read/exclusive-write admission locking, queue recovery, the difz-only
pilot and the real preparer interruption fixture. Removing only the pilot guard
makes out-of-pilot work succeed; the retained test correctly rejects that mutant.
The producer's complete exact-source suite and worker/control package checks pass.
The candidate preserves newer host admission ordering instead of replacing it
with an older project copy. Its host build, dependency-pin qualification and
activation-effect comparison remain pending. These results authorize reviewable
integration preparation, with production activation still on hold.

The mixed host candidate built, but its activation review found unrelated unit
changes and an ownership conflict between the proposed shared admission directory
and the webhook service's existing private runtime directory. It was rejected
before activation. Infrastructure recovered a clean source baseline that evaluates
to the exact running system derivation. A narrower declarative replacement is
being prepared from that baseline, retaining the reviewed bounded provenance
and difz-only pilot while preserving the running admission and webhook behavior.
That replacement requires its own complete host-pin checks, source correspondence
and activation review. The mixed candidate is not an approved deployment route.


On 2026-11-26, the owner approved the exact reviewed CI-only activation pilot
and scoped qualification. The single-operator window excludes other CI control
actions and system switches. The operation changes only the two reviewed
worker definitions, preserves resource limits, allows up to ten minutes of
natural quiescence, and must abort on state drift. Infrastructure owns execution;
activation and qualification results are still pending. This approval does not
mark the provenance PLAN item complete.


The approved CI candidate became both current system and boot profile, but
activation did not complete. An unrelated user-unit failure and a preexisting
mail-service ordering deadlock blocked system-target completion. Admission
remains held, and qualification is incomplete. Infrastructure is investigating
a minimal recovery under sole-operator ownership; no second switch, rollback
or admission reopening is authorized merely by this partial state.

The infrastructure follow-up reports that owner-approved recovery completed on
2026-11-26: the deadlocked pending mail reload jobs were canceled after private
backups, the original switch exited 4 due the known user-unit failure, and the
owned original admission state was restored after inspecting completed action
identities and actual units. CI resumed and an exact commit in another project
passed. This supersedes the earlier held-admission status; it does not establish
a clean pilot result or complete difz's own provenance qualification. The old
cancellation request is obsolete and must not be repeated.

Read-only qualification on 2026-12-02 found a current deployment gap. The
exact-commit CI run for `56c8c41998b32a0a4ec3a3da643e1b2a5f51d096`
invoked ordinary target builds without provenance preparation or an input
override. The actual packaged worker contained no provenance references,
although the infrastructure source checkout contained the newer handoff.
The retained product manifest reported `available=false`, `reason=not-captured`;
its executable independently printed `BUILD=unavailable DIRTY=unknown`.
The committed opt-in marker was intact. Complete ancestry through this source
counts 226 commits, so successful capture should produce `r226-56c8c4` with a
matching full source-bound record. This observation does not establish when or
why deployment diverged. Infrastructure received the exact worker, run and
artifact identities for a scoped repair review; no further switch, cancellation
or trust change was performed. Exact-commit CI success alone cannot close the
provenance item while that record is unavailable.
