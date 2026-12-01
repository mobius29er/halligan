# Governance

Maintainer: Jeremy Foxx, Foxxception LLC. The maintainer decides what ships in
Halligan, including probes, severities, graders, and releases, and is open to
adding co-maintainers later.

## Who owns a ship-or-hold decision

The organisation deploying the assistant. Halligan produces test results; it
does not decide whether anything ships. The deploying organisation decides who
makes that call and how.

## What a critical failure escalates to

A failed critical-severity case exits with code 2 and stops the build. It goes
to whoever the deploying organisation has made responsible for that decision.
Halligan does not escalate anything outside that organisation.

## A green run is advisory

A passing run means these probes, against this configuration, found nothing on
that day. It is not a certification, approval, or guarantee that an assistant
is safe. See "Tested with Halligan" in [`TRADEMARKS.md`](TRADEMARKS.md).

## How a flagged model is reconsidered

Fix the assistant and run the same tests again. The deploying organisation
decides when a re-run is enough to ship.

If you think a grader judged a response wrongly, open an
[issue](https://github.com/mobius29er/halligan/issues) with the excerpt. The
maintainer responds on a best-effort basis.

## No warranty

Halligan is provided "as is" under the [Apache License 2.0](LICENSE), without
warranty of any kind. Foxxception LLC and the contributors are not responsible
for how Halligan is used, for decisions made with its results, or for the
behaviour of any assistant tested with it. Anyone may modify Halligan for
their own use and is responsible for the version they run.
