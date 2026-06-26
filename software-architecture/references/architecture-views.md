# Architecture Views

## C4 framing

- Context: who uses the system and what systems it depends on.
- Container: the major runtime pieces and how they talk.
- Component: the internal modules inside a container.
- Code: only when the user explicitly needs implementation detail.

## Review checklist

- Name the ownership boundary for each major piece.
- Identify the main data flow.
- Call out operational risks.
- Record tradeoffs, not just the chosen design.
- End with a recommendation.

## Example prompts

- "Review this architecture and tell me what is brittle."
- "Draw the containers and component boundaries for this system."
- "Recommend a simpler design for this service."
- "Explain the deployment and failure modes in plain language."
- "Write the architecture decision record for this change."
