# What to look for

Read at standard and above. These are prompts for a careful reader, not a list to tick: use the parts the change calls for.

## Is it right

- **Logic:** conditions, boundaries, off-by-one, operator precedence, early returns.
- **Edge values:** empty, null, zero, negative, very large, duplicates, unicode, time zones and daylight saving, rounding, text where a number is expected.
- **States:** empty, loading and error states exist and say something useful.
- **Concurrency:** races, work started and never awaited, failures nobody handles, a late answer from a superseded request overwriting a newer one, cleanup when a screen, request or process goes away.
- **Writes:** double submit and retries; a batch that fails part-way (each item reported, saved items never resent or marked failed); the server's answer (id, version) applied to the record that was actually sent.
- **Data from outside** (input, network answers, files, the environment) is validated or decoded where it enters, not cast. Settings are parsed once at start-up, and a bad value is refused.
- **Types that lie:** casts and assertions that hide a real case, such as a null or a missing field.
- **Identity:** text shown to users is never a key, a comparison or a submitted value.
- **Errors:** failures are told apart by kind (network, session, server, unreadable answer), recognised by type or code, logged with context, and shown as what happened and what to do next. No silent fallback to a default, a mock or stale data. A failure value that isn't the error type the code expects is still logged as what it is.
- **Growth:** a call per row, a render loop, a list, map, cache or retry with no upper limit.
- **Accessibility:** controls have labels, everything works by keyboard, focus is visible and goes where a user expects, and text has enough contrast.

## Does what worked still work

- Find every user of what changed: imports and call sites, and the string forms too (route strings, event names, config keys, style names).
- Changed shapes: component inputs, exports, routes, request and response fields, cookies, config keys and their defaults, database columns.
- Other repos that consume it: see "Looking things up" in SKILL.md.
- An intended change to existing behaviour is declared, and pinned by a test that passes on the old code and changes in the same commit as the behaviour.
- **Data migrations:** no long locks on big tables, old and new code both work during the release, there is a way back, and backfills are safe to run twice.
- **Evidence that counts** for each thing that depends on the change (the "Still works" lines):
  - logic: named tests that cover the dependent path, passing;
  - UI: the repo's visual or screenshot checks for the affected screens, and keyboard and focus checks where it is interactive;
  - an API or contract: contract checks, or recorded requests and responses, unchanged unless the change is about them;
  - data: existing rows still read and write correctly;
  - configuration: defaults unchanged, and every environment's value considered;
  - dependencies: the lockfile changes only what was meant, the changelog between the versions holds no break that touches the usage, and the suite and the build are green.

## Is it safe

- **Access:** every protected action is authorised on the server. Tenant scope (which company or customer a request acts for) is bound on the server and kept in every query. Ids and scope are never taken on trust from the client.
- **The checked value is the used value:** what was validated is what gets sent or stored, not a re-read or re-encoded copy.
- **Filters fail closed:** anything a security or privacy check can't read is refused, not waved through.
- **Injection and output:** queries, shell commands, HTML. No unsafe HTML from data, and no open redirects.
- **Secrets and personal data:** none in code, fixtures, logs or error messages, and no committed env or key files.
- **Money and ids:** money in integer minor units with a currency code, or a decimal type; never floating point; in client code, never totals the server owns. Ids larger than the receiving side's number type can hold travel as strings.
- **Web serving:** the security headers the platform calls for; the client's address taken from forwarding headers only through trusted proxies; cross-site writes refused.
- **A pass-through or proxy** forwards only the headers and paths it means to, keeps a request body framed as it arrived (by a length or chunked, whatever the method), can't be steered to another host, and doesn't leak cookies across sites.
- **Servers and containers:** one bad request can't take the process down; requests have timeouts; images run as a user that can't write the code, and carry no secrets.

## Is it proven

- New or changed behaviour has a test through its public surface, with the error and negative cases.
- A bug fix has a test that fails without the fix. A test's name matches what it asserts, and one named for a failure path takes that path: an assertion that an empty or wrong result also satisfies proves nothing.
- No test is deleted, skipped or weakened without a stated reason, and coverage doesn't drop.
- Tests aren't brittle: no fixed sleeps, no reliance on order or timing, no snapshot standing in for an assertion, no asserting on styling or internals. Mocks and timers are restored after each test.
- A check that guards the repo (a lint rule, a custom test) can actually fail: no skip or catch turns it into a silent pass.

## Rules and fit

- One job, one way: search for how the repo already does this before accepting a new mechanism, helper or dependency.
- Versions are pinned, AI model names included. A new dependency has a reason, is maintained, carries a licence the project can use, and is the package meant, not a look-alike name.
- Text shown to users goes through the repo's translations when it has them, in every language it ships.
- Generated files are regenerated, not edited by hand. Exported names, routes, flags and output formats stay stable unless the change is about them.
- Docs change with the code: a changed command, route or setting is changed where it is documented, the agent docs included.
- Risky behaviour ships behind a switch or a gradual rollout, with a way back. An old system is replaced piece by piece, not in one go.

## Clean code and history

- Scan the added lines first for the habits under "Worth fixing" in SKILL.md, for anything shaped like a secret, and for what an agent tends to leave: suppression comments, skipped tests, snapshots updated just to go green, mocks of the very unit under test, and options or functions that don't exist in the installed version.
- Comments say why, not what. No history, ticket keys or customer names in code, unless the repo's own convention puts a ticket key there.
- Use `git log` and `git blame` on the touched lines. Is this repairing the author's own recent commit, flipping a value back, a third try at one fix, or undoing someone else's recent work without a reason?
- Each commit has one purpose, a title that covers everything in it, and a message in the repo's format that says exactly what the change does.
- A merge request: the description says what it delivers, what behaves differently, what is left out, how to roll it back and what was checked.
