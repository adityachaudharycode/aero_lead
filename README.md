# LeadFit — B2B prospect list audit

Independent AeroLeads growth experiment, built with ChatGPT. No affiliation or live AeroLeads integration is implied.

## Run
Open `index.html` in a modern browser. Click **Audit my list** to analyze the preloaded synthetic contacts. Upload your own CSV or change the ICP criteria and rerun. Export unique contacts, or follow the tracked link to AeroLeads. No installation, network connection for analysis, or API key is needed.

## Growth hypothesis
A free, privacy-preserving contact list audit attracts sales teams with existing data problems. Showing high-fit prospects with missing work emails or phones creates a timely reason to try AeroLeads enrichment. The CTA uses UTM tags. For a real experiment, publish the page, distribute it in relevant sales communities with permission, and track visits, audit completions, export events, CTA clicks and attributed signups. Run for one week and compare with a baseline or alternate CTA. No measured acquisition outcomes are claimed. Session counters in the demo are not production analytics.

## Implementation
Pure HTML/CSS/JavaScript. Fit is a deterministic weighted rule, not an AI inference: role 40%, industry 30%, location 15%, headcount 15%, normalized across active filters. Match is keyword substring based; headcount must be numeric. Data quality counts populated fields and checks email syntax only. Duplicate detection matches valid-looking email or name + company and retains the first row. These are heuristic checks; neither email deliverability nor real-world identity is verified. Data stays client-side. CSV exports neutralize spreadsheet formula prefixes. Synthetic sample addresses use reserved example domains.

## Test evidence
Nine Node.js assertions passed on the core functions: sample unique count (6), duplicate count (1), high-fit count (4), malformed email count (1), quoted CSV parsing, unclosed quote rejection, wrong column count rejection, no-active-filter handling, and export formula protection. Sample completeness score: 81%. Browser interaction and cross-device layout have not been independently tested.

## Publish
Upload `index.html` to a public GitHub repository, then enable GitHub Pages from Settings → Pages → Deploy from a branch → main / root. Alternatively, deploy the folder to a static host. Verify the generated HTTPS URL in a signed-out browser before submitting it. The project is not publicly hosted yet.

## AI usage and prompts
See `PROMPTS.md` for the user-provided task and the reproducible implementation specification.
