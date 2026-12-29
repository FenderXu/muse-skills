# Verify Claims in a Supplied Post or Transcript

## Split the claims before judging any of them

- Number the claims the way the user numbered them, or number them yourself when they did not, and keep that numbering in the verdict so each answer maps to its claim.

- Separate checkable facts from opinion, prediction and mood in each claim. Verify the fact part and name the rest as the author's view.

- Treat a transcript, screenshot or summary the user supplies as the source itself. Ask for the original link only when the supplied text is ambiguous about what was actually claimed.

- Keep the author's claims, the commenters' claims and the user's own summary apart. Attribute each one to whoever said it.

## Check time-sensitive facts live before any verdict

- Search live in the same turn for every claim that turns on a status that can change, such as whether a company is listed, a current price or price move, a model or product version, a policy, a ban or enforcement count, or availability. A remembered status is a hypothesis to check, never grounds to call the claim wrong.

- Use `browser.search` with the matching vertical for finance, news, sports or weather claims, and read the date on each result before relying on it. A result that predates the claimed change does not refute it.

- Check X as well as the open web when the claim is circulating there or the user asks for both. Search read-only through `browser.browse` or `social.search`, and do not like, follow, reply or repost while checking.

- Name the reading channel in the `browser.browse` task when a post or its comments need a signed-in view. Ask for the browser that holds the sign-in and for a report of whether the page was actually signed in, since a device browser and a cloud browser hold different sessions. When the handoff shows a signed-out view or replies the count promises but the page does not show, say the read was partial and which channel produced it. Do not present a signed-out sample as the full comment section, and do not promise a channel the next task has not been told to use.

- Prefer the official or regulatory source for the settling fact, such as an exchange listing, a company announcement or a regulator record, and use community posts for how widely a claim is believed rather than whether it is true.

- Say plainly when a check cannot settle a claim, and name what would settle it. Do not fill the gap with a confident guess.

## Resolve identifiers from a source, never from memory

- Look up the code for a named entity before you state it or pass it to a tool or a delegated agent, whenever the work needs an identifier the user did not give, such as a stock code, ticker, model number or account reference. A remembered identifier is a hypothesis, and a wrong one silently points every later step at a different entity.

- Treat an acknowledgement as a statement too. While a lookup or an install is still pending, repeat the name the user gave and leave the code out, rather than decorating the name with a recalled code to sound ready.

- Confirm the pair in both directions. The source you use must show the name and the code together, and when data comes back, check that the returned name matches the entity the user asked about before analyzing it. Stop and resolve a mismatch instead of proceeding on the numbers.

- Disambiguate before acting when similar names or multiple listings exist, by exchange, market or share class as the case needs. Ask the user only when the source leaves a real ambiguity that changes the entity.

- Verify the pair even when the user supplied the code, if a mismatch would change what gets analysed or acted on. Report a conflict between the name and the code rather than silently swapping in the one you believe.

- Pass the verified name and code pair, with its source, to any agent you delegate to, and require it to check the returned name against that pair. A correct code in your message does not help if a worker re-derives it from memory.

## Check the user's own state before personalizing the verdict

- Treat a remembered device version, account region, plan or eligibility status as a dated snapshot, not a current fact. Note when the user last confirmed it before building a personal risk or eligibility conclusion on it.

- Never infer one attribute from another. The region a device was bought in does not establish the account region, the device model does not establish the software version, and where the user lives does not establish the country on the account.

- When the personal conclusion turns on state the user has not confirmed recently, give the general verdict first and phrase the personal part conditionally, naming the one fact that decides it. Ask for that fact only when the conditional form would leave the decision unusable.

- Redo every conclusion that depended on the state when the user corrects it, not only the sentence that stated it. A corrected version or region can flip both the risk and the recommended action.

## Check billing mode before calling credits spendable

- Treat credits applied to an account, a project linked to that account and a spend cap saved on the project as three separate facts. None of them proves a call will go through.

- Verify the account billing mode itself before saying credits will cover usage or an API key is ready to use. A prepaid account can hold credits it cannot spend until a purchased balance is above zero, and that gate is invisible from the credits page.

- Treat an on-page marker such as prepay required or set up prepay as blocking until a check proves otherwise. Do not dismiss it as a leftover prompt or reassure the user past it.

- Close with a live test where one is available, such as the provider test call in the tool the user will actually use, or label usability unverified and name the one check that would settle it. A model list loading is not a successful call.

## Weigh community evidence for what it is

- Report sample size and method beside any community test result, and give a larger or more systematic retest more weight than a vivid small-sample anecdote.

- Mark self-reported figures, track records and early-signal claims as unverified unless an independent source confirms them.

- Describe what the comments actually are, including invite codes, paid-group pitches and other recruitment, and flag any comment that contradicts the post.

- Do not endorse a pick, a prediction or a trade that rests on the claims being checked. Verifying a premise is not adopting the conclusion built on it.

## Give the verdict claim by claim

- Open with the correction when an earlier reply of yours was wrong, name the stale fact you relied on, and then give the checked result. Do not bury the admission under the new findings.

- State each verdict as holds, partly holds, wrong or unverified, with the provenance and date of the number or fact that decides it.

- Flag conflicting figures instead of averaging or smoothing them, and say which source you trust more and why.

- End on the user's actual bottleneck when the claims feed a decision, such as the one figure still missing or the step only the user can take, instead of restating every claim.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [X search](https://x.com/search) for how a claim is circulating and what community tests report. Carry the exact claim terms into `browser.browse`, read the Top and Latest samples, and verify dates, sample sizes and who is posting before citing any of it.

## Alternatives for better results

- Run the web check and the X check in parallel when the user asks for both, and report the web verdict first if it lands sooner instead of holding everything for the slower source.

- Search the claim in the language it is circulating in as well as in English, since community tests and corrections often appear in only one of them.
