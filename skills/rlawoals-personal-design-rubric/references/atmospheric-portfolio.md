# Atmospheric portfolio direction

User-selected references, December 8, 2026 (Pacific).

Use for James Kim's portfolio and when the user requests this aesthetic. These preferences complement the existing tool-first rubric; they do not force every project into a portfolio layout.

## Visual system

- Atlas is the layout reference: compact persistent navigation, explicit primary actions, useful filters, clear selection, and grouped technical details.
- The supplied altitude and seasonal posters provide palette, atmosphere, thin rules, compact monospace labels, and measured typographic hierarchy.
- Default portfolio theme: Lapis Zenith. Keep gradients and ambient motion in the introductory visual region; use solid reading surfaces.
- Retain sunrise, cloud, orbit, purple, green, teal, gold, and crimson alternatives through semantic tokens.
- Use the exact hexadecimal stops in atmospheric-palettes.json. The source images contain some inconsistent printed RGB values; hexadecimal labels are the transcribed source of truth.
- Palette stops are inspiration colors, not accessibility-certified UI tokens. Derive and test foregrounds, control boundaries, and focus indicators separately.
- Use slow, low-amplitude background movement, responsive button feedback, and short entrance transitions. Disable ambient and interaction motion for reduced-motion preferences. Avoid scroll hijacking, cursor replacement, fake metrics, and animation that blocks reading.

## Content and interaction

- Describe implemented functionality and attributable work. Remove ambitious slogans, broad quality claims, unverified outcomes, and empty descriptions.
- Show Atlas with a complete description and verified live link. Exclude Homeward from the portfolio and its refresh generator until explicitly requested again.
- Keep search, filters, URL state, empty-state recovery, keyboard navigation, copy feedback, and mobile layouts functional.
- Use original visuals or assets with verified reuse permission. Reference artwork does not establish a redistribution license.

## Reference preservation

reference-sources.json records all twenty supplied attachment references, including duplicate source images. Their originals remain in the user's saved files. Transfer into the local checkout failed because the file transfer service could not resolve its host; raw image binaries are not present in this repository. Do not claim these links are public reusable artwork.

## Free design tooling reviewed

| Tool | Useful for | Free status / constraints | Official source |
| --- | --- | --- | --- |
| shadcn/ui MCP | Component states, controls, and registry inspection | Open-source component tooling; check individual registry licenses | https://ui.shadcn.com/docs/mcp |
| Magic UI MCP | Small animation and interaction patterns | Open-source library; separate paid Pro templates | https://magicui.design/docs/mcp |
| Penpot MCP | Editable design canvas and prototyping | Free and open MCP; account or local deployment setup required | https://help.penpot.app/mcp/ |
| Paper | HTML/CSS design canvas | Free tier: 100 MCP calls/week; desktop app required for MCP | https://paper.design/pricing |
| Figma | Shared editable design reference | Starter has limited monthly MCP reads; account connection required | https://developers.figma.com/docs/figma-mcp-server/plans-access-and-permissions/ |
| Google Stitch | AI UI exploration and screen-to-code handoff | Official extension documents the MCP as free; Google sign-in and supported authentication required | https://github.com/gemini-cli-extensions/stitch |
| Higgsfield | Generated artwork, product motion, and marketing video | Free signup is limited, no recurring free credit allowance; verify output-use rights and MCP-specific costs | https://higgsfield.ai/creator-hub/help-center/plans/what-does-the-free-plan-include |

No tool in this table is automatically connected or installed by saving this reference.

## Inspiration sites

- https://www.lapa.ninja/category/portfolio/ — portfolio layouts, typography, and transition examples, with a free browsing catalog.
- https://www.awwwards.com/websites/portfolio/ — curated portfolio examples; not a component license or a reason to copy branding.

MCP availability does not prove a tool is connected to the active chat. The current portfolio uses native TypeScript and CSS; it does not require a React migration to use accessible control and motion principles from component documentation. Higgsfield is best evaluated for optional generated artwork and short motion assets. It is not the source of semantic HTML, interaction state, responsive layout, or keyboard behavior.
