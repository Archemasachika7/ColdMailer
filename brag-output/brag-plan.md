# Brag Plan: ColdMailer

## What is this app?
ColdMailer is an encrypted, block-based cold-outreach engine — it turns internship/recruiter/HR outreach into reusable Companies, Contacts, and Campaigns, with a live-rendering HTML template builder, scheduled sends, and IMAP reply tracking, all wrapped in a cyan-on-black terminal aesthetic.

## The angle
"Mission control for cold outreach." The video treats the app like a hacker's ops console — not a cheerful SaaS tool. The joke/hook is the contrast between the deadly serious, glowing-terminal presentation and the very relatable, slightly desperate act of emailing 50 recruiters before your coffee gets cold. We lean into the product's own real tagline rather than inventing one.

## Hook (first 2-3 seconds)
Black screen. A single terminal cursor blinks. The animated cyan grid drifts in underneath. Then the wordmark "COLDMAILER" slams in, IBM Plex Mono, with the scanline sweeping across it once. Cut fast.

## Key moments (the middle)
- The **block-based template editor**: block rows toggle on/off (switches flipping cyan), a `{{ company.name }}` variable chip gets clicked and inserted into a line — showing real personalization mechanics, not a mockup.
- The **live preview updating in real time**: as blocks toggle, the desktop email preview pane visibly re-renders the rendered email — this is the single most "it actually works" beat in the whole product.
- The **campaign send flow**: a recipient list with status chips (`pending → sent`), and the daily-limit dial ticking up (`14/50`) — grounding it in the real send-limit mechanic from the account manager.

## Outro / punchline
Final card: the real README line — "50 cold emails before your first coffee." — set in giant Syne display type over the drifting grid, cyan glow, then a hard cut to black holding the wordmark + a small "encrypted · scheduled · tracked" mono tagline.

## User flow worth showing
1. **Entry**: Templates page — pick "Internship 2027" campaign type, block presets populate.
2. **Key action**: toggle a block, insert a `{{ company.name }}` variable into the subject line.
3. **Result**: live preview pane re-renders instantly with the variable resolved (e.g. "...at WSP"), then cut to Campaigns page showing the recipient sent with a status chip flipping to "sent."

## Tone
- Preset: `cinematic`
- Creative direction: hacker mission-control for job outreach — neon terminal, drifting grid, scanline sweeps, glowing cyan accents on black
- Interpretation: Big, confident type; wide dramatic holds on the wordmark and punchline; restrained but deliberate motion on the UI recreations (no bouncy/cutesy easing — snap and glow instead); transitions are dramatic wipes/crossfades, not playful bounces.

## Format: landscape — 1920x1080
## Duration: 20 seconds

## Visual identity (from the project)
- Background: `#080b10`
- Surface panels: `#0d1117` / `#111720`
- Accent: `#00f2ff` (cyan), glow via `box-shadow`/`text-shadow` in cyan
- Text: `#c9d1d9` primary, `#58a6a6` dim/secondary
- Display font: Syne (700/800 weight, uppercase, wide tracking)
- Body / label font: IBM Plex Mono (uppercase, letter-spaced labels); Manrope for body copy
- Strongest visual element: the animated grid-drift + scanline atmosphere layer combined with the live template preview panel re-rendering on block toggle

## Share copy (draft)
Built ColdMailer: an encrypted, block-based cold outreach engine — templates that re-render live, campaigns that track replies, and 50 personalized emails before your coffee gets cold.

## Audio direction
- Role: cinematic support with restrained audio-reactive presence
- Music: dark, minimal synth/cinematic bed — low swell building through the middle, no drums until the final punch
- Music treatment: starts near-silent under the cursor blink, swells into the wordmark hit, sustains under the UI beats, hard fade/cut on the final punchline card
- Music cue guidance: to be detected at composition time (no bundled track chosen yet) — target 1 strong cue at the wordmark slam (~0.03), 1 at the live-preview re-render beat (~0.55), 1 at the punchline card (~0.85 of runtime)
- Audio-reactive treatment: subtle — cyan glow intensity on the wordmark/grid may breathe with music energy; no waveform bars, no literal visualizer
- SFX posture: sparse, motion-matched — a soft electronic "tick" on each block-toggle switch flip, a subtle "shutter" on the variable-chip insert, a clean status-chip "confirm" blip when a recipient flips to sent
- Audio-coupled moments: block switches toggling one after another (tick per toggle), variable chip insert (typed/inserted sound), status chip flip to "sent" (confirm blip)
- Restraint rule: no cheerful chimes, no upbeat "SaaS" percussion loops — everything stays low, dark, and deliberate to match the terminal aesthetic

## Storyboard

### Scene 1 — Cold open — 2.5s
Black screen, single blinking terminal cursor centered. Grid begins drifting in behind it, faint. No text yet beyond the cursor.
Sequential/interaction: none
Audio intent: tension, anticipation — near-silent bed rising
Audio-coupled idea: none
Music: cinematic bed, very low
Transition mood: hard → Scene 2

### Scene 2 — Wordmark slam — 2.5s
"COLDMAILER" slams in, full-bleed, Syne 800, cyan glow. Scanline sweeps across it once, left to right. Small mono subhead beneath: "cold outreach, encrypted."
Sequential/interaction: none
Audio intent: the hit — this is the hook payoff
Audio-coupled idea: wordmark entrance synced to a music downbeat
Music: swell into first beat
Transition mood: dramatic wipe → Scene 3

### Scene 3 — Template editor / block toggles — 4.5s
Recreate the block-row list (Greeting, Personal Opening, Skills, Internship Inquiry...) with switches. Two switches flip on in sequence (cyan glow snaps on). A variable chip `{{ company.name }}` is "clicked" and inserted into a subject line input.
Sequential/interaction: yes — two block switches flip on one after another (~0.4s apart), then the variable chip insert
Audio intent: mechanical, precise — the product doing real work
Audio-coupled idea: soft tick per switch flip; a distinct insert sound on the chip click
Music: sustained bed, steady
Transition mood: clean → Scene 4

### Scene 4 — Live preview re-renders — 4s
Cut to the preview pane: subject line shows "...Internship Interest — {{ company.name }}" then instantly re-renders to "...Internship Interest — WSP" as the variable resolves. Desktop preview mail card visible with real block copy.
Sequential/interaction: yes — one sharp re-render moment, text swap on the resolved variable
Audio intent: payoff — "it actually works"
Audio-coupled idea: a clean confirm/shutter sound exactly on the text swap
Music: steady, slight lift
Transition mood: soft crossfade → Scene 5

### Scene 5 — Campaign send + status flip — 3.5s
Recipient row: name/company, status chip "pending" flips to "sent" (color shift to cyan/green, small glow pulse). Small daily-limit readout ticks (e.g. "14/50").
Sequential/interaction: yes — status chip flip is the single beat; limit counter ticks up alongside it
Audio intent: satisfying confirm
Audio-coupled idea: confirm blip exactly on the chip flip
Music: begin pulling back
Transition mood: dramatic wipe → Scene 6

### Scene 6 — Punchline / outro — 3s
Cut to black. Giant Syne type: "50 cold emails before your first coffee." Grid drifting faint behind it. Beat, then small mono line fades in beneath: "encrypted · scheduled · tracked." Hold.
Sequential/interaction: none
Audio intent: land the line, then silence
Audio-coupled idea: none
Music: swell cuts hard right after the line lands, then near-silence under the hold
Transition mood: hard cut → end

**Music mood for this video:** cinematic
**Audio summary:** A dark, minimal cinematic bed rises from near-silence under the cold open, hits its first swell on the wordmark slam, stays steady and precise through the product beats (ticks and confirm blips matched to real UI actions), and cuts hard right after the punchline line lands, leaving the final hold in near-silence.
