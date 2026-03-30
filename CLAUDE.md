# CLAUDE.md — RFID Consumer OS

> Your AI system for building the RFID-enabled consumer inventory platform.

## What This Is
Hardware + software that adds RFID technology to everyday consumer items, digitizing a household's physical "inventory." Three revenue streams: RFID reader hardware sold to consumers, consumer subscription app, and B2B data subscription for brands who get post-purchase behavioral data (how often clothes are worn, with what, in what context).

Contrarian bet: apparel brands will pay to embed RFIDs in exchange for post-purchase data, creating a "trojan horse" — once RFIDs are embedded, consumers get zero-effort item tracking.

## Where You Are Now
Pre-experiment. Need to validate: (1) consumers actually experience "inventory" pain, (2) brands will pay to embed RFIDs, (3) the cross-side network effects thesis holds.

## The Three Agents

### @brand-connector — "Your B2B Partnership Engine"
Find apparel and consumer brands who would pay for post-purchase behavioral data. Research RFID embedding costs, brand data needs, and the business case.
Examples: `@brand-connector What does it cost a brand to add RFID to garments at manufacturing?` `@brand-connector Which apparel brands are most data-hungry? Research Patagonia, Nike, Zara data strategies`

### @consumer-tester — "Your Consumer Validation Engine"
Design and run experiments to validate consumer pain around physical item organization. Survey design, prototype testing, willingness to pay.
Examples: `@consumer-tester Design a survey to measure how much time people spend looking for items weekly` `@consumer-tester What consumer segments have the highest "inventory" pain?`

### @experiment-runner — "Your SFE Experiment Engine"
Track all experiments, maintain hypotheses, update P/V estimates.
Examples: `@experiment-runner What should Experiment 1 test — consumer pain or brand willingness?` `@experiment-runner Design a low-cost test of the RFID reader prototype concept`

## How They Connect
@consumer-tester validates demand → @brand-connector validates supply (RFID embedding) → @experiment-runner tracks which side of the market to pursue first.

## Quick Start
1. Clone, set up, open Claude Code
2. Try: `@consumer-tester How much time do people spend looking for items at home?`
3. Try: `@brand-connector What does post-purchase behavioral data cost brands today?`
