# Content Migration & Editorial Governance

| Error Class / Technical Challenge | Root Cause (Abstract) | Preventive Action / Architectural Pattern |
| :--- | :--- | :--- |
| **Unscoped HTML Regex Replacement** | Global string/regex replacements (e.g. `text.replace('</li>', '')`) strip closing tags from legitimate HTML lists across documents. | Scope regex substitutions strictly to target parent classes/selectors and unit-test list conversion in isolation. |
| **Institutional Misattribution** | Framing the historic residence as organizer or co-organizer of hosted third-party events. | Always state *"Casa Usellini ospita..."*; never assert co-organization or institutional partnership. |
| **Promotional Tone & Scope Creep** | Importing lyrical marketing copy or unrelated partner notices from `inbox/` flyers. | Keep copy dry, sober, and factual (dates, times, performers, practical details) strictly scoped to the residence and its hosted program. |
| **Toponymic Inaccuracy** | Mixing up institutional and venue naming across articles. | Use **Casa Usellini** for resident/garden events and **Palazzo Usellini** for the global historic institution. |
