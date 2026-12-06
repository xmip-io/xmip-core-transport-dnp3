# xmip-core-transport-dnp3

DNP3 (Distributed Network Protocol 3, IEEE 1815) over TCP (Transmission Control Protocol): one application fragment is one Stream, reassembled from the link frames and transport segments that carried it. A Receive Location listens as the outstation and hands each fragment up; a Send Location connects as the master and sends one. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Receive Location binds its listener as its transport is opened and keeps it (`Configured::listening`, `transport::serving::Serving`): a master that connects between two receives is queued for the next, and each master's connection stays open between its fragments, the next fragment taken from whichever master sends first. The origin URI carries what the link knew: `dnp3://<peer>/<master's link address>?destination=<outstation's link address>&seq=<transport sequence>`.

A Send Location keeps one connection per outstation (`transport::Pool`), its link states reset once, and gathers the whole body before it sends, since one fragment carries it.

## Acknowledgement

The master is answered after the whole receive cycle. It sends a fragment's last segment as confirmed user data and waits for the link's answer, a secondary function code of IEEE 1815-2012 chapter 9:

- Accepted answers ACK (acknowledge).
- Refused answers `NOT_SUPPORTED` (function 15), the link layer's one permanent answer: the master's send fails as permanent and the fragment is not sent again.
- Failed answers NACK (negative acknowledge): the master's send fails as retryable and the fragment is sent again.

A fragment let go without a verdict shuts its connection (`transport::answer::Answer`), so the master is not left waiting and sends it again. A master that sends unconfirmed user data waits for nothing: such a fragment is at most once. The confirmed last segment costs one link round trip per fragment, and the reset one per connection. A NACK or `NOT_SUPPORTED` fails a Send Location's send and keeps its connection.

## Security

- **The wire.** In the clear both ways: a Receive Location listens on plain TCP, without the node's guard, and a Send Location connects on plain TCP.
- **What it presents.** Nothing. A Location naming a `secret` is refused as the node starts.
- **Not spoken yet.** DNP3's Secure Authentication (IEEE 1815-2012 chapter 7); open problem 278.

## Not built yet

- The serial carrier, through [xmip-core-transport-serial](https://github.com/xmip-io/xmip-core-transport-serial).

## The declaration

`src/declaration.rs` declares the settings below and the scheme `dnp3`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). The code alone takes the estate's codec, for the link layer's CRC-16/DNP (cyclic redundancy check).

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `source` | send | required | the master's own link address |
| `destination` | send | required | the outstation's link address the master writes to |
| `timeout` | both | optional | how long a peer stalled mid-frame is waited on; unbounded if absent |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
