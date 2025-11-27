I’ve published an IETF Internet-Draft proposing standardized semantics for “Passive Hot Reload”.

Draft:
https://datatracker.ietf.org/doc/draft-ahrweiler-hotreload/

This mechanism allows servers to reload configuration/state without interrupting active connections or restarting processes. It is already implemented in production in the FoxyFy Web Server across 35+ global PoPs.

This thread is intended as the public feedback and discussion space for the draft.

I’d appreciate input on:
- Does this solve a real operational problem in your environment?
- How does this compare to reload models you rely on (nginx, HAProxy, systemd, etc)?
- Are there edge cases or failure modes that feel under-specified?
- Is standardisation the right approach here?

All technical critique and suggestions are welcome.
