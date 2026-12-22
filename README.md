# Bastion (planned)

A pocket security monitor for your home: a small agent on a Raspberry Pi (or any Linux box)
watches the home network, and a phone app shows alerts over the LAN. Nakime Volt, shrunk to
one house.

## Pieces
- `agent` (Rust): DNS sinkhole with blocklists, new-device detection, a lightweight IDS
  (Suricata rules subset or eve.json from a real Suricata), weekly self-scan of your own
  devices. Exposes an authenticated local API (mTLS, paired by QR).
- `apps/mobile` (Expo, EAS): pairing, alerts feed, device list, block/allow.
- `apps/web` (Next.js on Vercel): landing page and docs at bastion.dhruvagrawat.com; no cloud
  relay by default, everything stays on the LAN.
