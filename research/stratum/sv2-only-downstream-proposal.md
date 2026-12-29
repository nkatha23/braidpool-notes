# SV2-only at the miner boundary — a design proposal

## Summary

Make SV2 the sole protocol a braidpool node accepts at its miner-facing (downstream) boundary.
Miners that speak SV1 connect through a local translator (tproxy) that converts SV1↔SV2; the node
itself never speaks SV1. This gives every connection into the pool a single authenticated, encrypted
protocol, concentrates braidpool's SV2-specific logic in one place, and matches the pool's scalability
model. It applies only to the downstream (miner→pool) boundary — the upstream/audit boundary stays
protocol-flexible.

## Background: how a miner can reach the pool today

Three paths, with three different security properties on the same boundary:

- **Plaintext SV1 over TCP** — legacy; unauthenticated and unencrypted.
- **SV1 over TLS** — encrypted, but still SV1 and unauthenticated at the protocol level.
- **SV2 via a translator** — Noise-encrypted *and* authenticated; the translator bridges SV1 miners.

Supporting all three means the node carries a dual protocol surface and a mix of security guarantees
for the same kind of connection.

## Proposal: SV2-only downstream

The node accepts only SV2 (with the Noise handshake). Every miner reaches it through a tproxy:

```
SV1 miner         ──(SV1, local)──►  translator / tproxy  ──(SV2 + Noise)──►  braidpool node
native SV2 miner  ───────────────►  translator / tproxy  ──(SV2 + Noise)──►  braidpool node
```

## Why

1. **One protocol, one security model.** Every WAN connection into the pool is SV2 with a Noise
   handshake — encrypted and authenticated (the pool proves its identity, so a man-in-the-middle
   cannot inject jobs). No plaintext stratum at the node, and no separate TLS path to maintain there.
2. **A single home for braidpool's SV2 extensions.** Binding bead metadata into the coinbase
   (the commitment) and partitioning the extranonce space are braidpool-specific. Funnelling every
   miner through the tproxy keeps that logic in one uniform entry point instead of duplicating it for
   direct connections.
3. **It matches the scalability model.** The tproxy absorbs the per-miner fan-out: the node holds a
   small number of tproxy connections (roughly one per region or farm), and each tproxy fans out to
   its local miners. That is what keeps job-delivery latency flat as the miner count grows.
4. **A simpler node.** The node sheds the SV1 stratum surface and its dual-path complexity.

## The key nuance: this relocates the plaintext leg, it does not remove it

An SV1 miner still speaks SV1 — to the tproxy. So the plaintext SV1 leg moves from miner→node to
miner→tproxy:

- If the tproxy runs **locally**, on the miner's own LAN, that leg is on a trusted network — plaintext
  is fine, and no TLS is needed anywhere.
- If the tproxy is **remote** (for example pool-operated), the miner→tproxy SV1 leg is plaintext over
  an untrusted network again, and would need TLS on the tproxy's SV1 side.

So the "SV2-only, no TLS" benefit holds cleanly only in the **local-tproxy model**: each miner or farm
runs its own translator next to its hardware. This is the same shape as a local mining shim, and it
doubles as the place a farm-local LAN delivery optimization (such as multicast) would live.

## Cost: adoption

Requiring SV2 means every SV1 miner must run a translator — "point your miner at the pool" becomes
"run a translator and point your miner at it." That is real friction for home and solo miners. It is
softened by the fact that a small local shim is becoming a normal part of a home mining setup, but it
is a genuine trade-off: made compulsory immediately, it excludes anyone unwilling or unable to run the
shim.

A phased migration avoids that:

1. SV2 via a tproxy is the recommended path.
2. Direct SV1 stays supported in the interim, **over TLS**, so direct connections are at least
   encrypted.
3. Direct SV1 is deprecated and then removed once tproxies are the normal entry point.

Under this framing, SV1-over-TLS is explicitly the bridge, not a permanent path.

## Scope: downstream only — the upstream/audit boundary is different

This applies only to the miner→pool (downstream) boundary. It does **not** apply to audit mode, where
the braidpool node connects up to an existing external pool as a client:

- braidpool does not control what an external upstream pool speaks; most speak SV1. It cannot mandate
  SV2 on a pool it does not run.
- The trust direction is reversed: a Noise handshake has the pool authenticate to the miner, but
  upstream the braidpool node is the client and the upstream authenticates to it.

So the upstream/audit path must stay protocol-flexible: SV1 required, SV2 optional where the upstream
supports it. Mandating SV2 upstream would only prevent auditing the SV1 pools that audit mode exists
to observe.

## End state

- **Downstream:** SV2-only at the node; every miner via a local tproxy; one authenticated, encrypted
  protocol; braidpool's SV2 extensions in one place; fan-out handled by the tproxy; no plaintext or
  TLS needed when tproxies are local.
- **Upstream/audit:** protocol-flexible; SV1 required, SV2 optional.
- **Migration:** SV2 recommended, SV1-over-TLS as the interim bridge for direct connections, direct
  SV1 removed once tproxies are standard.

## Open questions

- Do we commit to the local-tproxy model (each miner or farm runs its own translator), or also support
  pool-operated tproxies — which reintroduces TLS on the tproxy's SV1 side?
- What is the deprecation timeline for direct SV1?
- Should native SV2 miners be allowed to connect directly to the node, or always through a tproxy so
  the commitment-embedding logic stays in one place?
