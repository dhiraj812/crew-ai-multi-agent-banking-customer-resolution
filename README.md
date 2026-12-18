This project implements a goal-oriented multi-agent workflow in CrewAI for a retail-banking
customer-resolution scenario. Four specialised agents collaborate in a sequential chain — reading an
inbound customer message, applying bank policy, deciding whether the case can be resolved automatically or
must be escalated, and drafting a compliant reply. The escalation decision is made by a deterministic rules
engine rather than by the language model, so verdicts are reproducible and auditable. Each section below
explains one part of the architecture and shows the actual output captured from a live Vocareum run, followed
by a short interpretation. The final page states the design rationale and known limitations.
