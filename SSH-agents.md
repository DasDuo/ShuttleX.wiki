# SSH agents

ShuttleX never touches authentication. It builds an `ssh` command and hands it to your terminal — from there on it's between `ssh`, your keys and your agent. That's deliberate: ShuttleX stores no keys, no passwords and no passphrases, so there is nothing in its files worth stealing.

It also means **any** agent works, with nothing to configure in ShuttleX:

- [**Secretive**](https://github.com/maxgoedjen/Secretive) — keys live in the Mac's Secure Enclave and can't be extracted from it; every use is confirmed with Touch ID
- **1Password's SSH agent**
- the stock **`ssh-agent`**, with or without a hardware key (YubiKey and friends)

Set the agent up the way its own documentation describes — ShuttleX picks it up automatically, because your terminal's `ssh` does.

## Why "Open all" is staggered

An agent signs one request at a time, and a confirming agent like Secretive asks *you* for each one. Opening eight servers at once would stack up eight Touch ID prompts.

**Right-click a group header → "Open all N — staggered"** spaces the connections out instead, so each prompt arrives on its own. Set the delay in [Settings → General](Settings#general) (1–10 s, default 2 s).

Rule of thumb: that delay paces **your hand at the sensor**, not the network — which is why a fixed number works better here than it sounds. If you approve quickly, 1 s is plenty; if the Touch ID prompt tends to catch you off guard, go higher. Why ShuttleX doesn't detect readiness automatically: [Ideas → Considered but dropped](Ideas#considered-but-dropped).

## Why there is no agent *in* ShuttleX

ShuttleX is an SSH launcher. Shipping an agent would make it key management — generating, storing, backing up and revoking keys — which is a different product with very different security stakes, and one that [Secretive](https://github.com/maxgoedjen/Secretive) already does properly with hardware backing. The two tools split the job cleanly: ShuttleX decides *where* you connect, your agent decides *whether* you may. See also [Password manager integration](Ideas#considered-but-dropped), dropped for the same reason.
