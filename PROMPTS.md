# AI development notes

Tool: ChatGPT, used for product research, implementation, and core logic testing.

## Original task supplied in the application screenshot
"List 5 ranked growth ideas for a B2B contact-data tool. Then actually do one with Claude Code or another AI tool, and share a link to the result plus your prompts."

## User messages in the development conversation (verbatim)
- "you tell according to my skills"
- "i want copy paste answer"
- "i think in q1 wee need to do that lets fo that what you need"
- "i dont have n8n for now"
- The user then supplied the AeroLeads AI Expert – Growth Hacking job description.

## Reproducible implementation prompt (reconstructed from the agreed requirements and implementation, not a verbatim separate historical prompt)
Build a standalone, responsive B2B lead-list audit tool for an AeroLeads growth-hacking application. Research AeroLeads' existing tools first so the project complements rather than simply duplicates them. Use HTML, CSS and JavaScript without n8n, paid APIs or a backend. Accept CSV file upload and pasted CSV with synthetic demo data. Add configurable ICP filters for job role, industry, location and employee range. Calculate transparent weighted fit scores, flag duplicate contacts, missing fields and malformed email syntax, display a dashboard and allow export of deduplicated contacts. Recommend enrichment for high-fit contacts with missing or malformed contact details, linking to AeroLeads with UTM tags. Count audit, export and CTA events locally for demonstration. Keep contact data in the browser, avoid claiming real verification or live AI scoring, and label the demo as independent. Test CSV parsing, scoring, duplicate detection, malformed data, and spreadsheet formula protection. Document how the prototype could become a measurable weekly acquisition experiment.

## Sources consulted
- https://aeroleads.com/
- https://aeroleads.com/tools
- https://aeroleads.com/bulk-email-verifier
