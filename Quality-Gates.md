# Quality Gates (ub-mode)

The framework code is held to [ub-mode](https://github.com/unclebob/ub-mode), Uncle Bob's reduced engineering rules: *First Make it Work → Then Make it Right → Follow Practice*. The project's adaptation is in `.claude/skills/ub-mode/SKILL.md`. Its "Project Appendix" is the authoritative list of commands and rules.

All gates are **offline**. They run unit tests against fakes and local servers, never against play-qa.com.

## Commands

| Goal | Command | Passes when |
|---|---|---|
| **All gates** | `mvn -Pquality verify` **and** `tools/dryer/dryer-gate.sh` | both exit 0 |
| Unit tests only (fast) | `mvn -q -Pquality test -Djacoco.skip=true` | green |
| CRAP over an existing report | `java tools/crap/Crap.java target/site/jacoco/jacoco.xml 10` | every method CRAP < 10 |
| CPD only | `mvn -Pquality pmd:cpd-check` | no clone ≥ 85 tokens |
| Dryer only | `tools/dryer/dryer-gate.sh [threshold]` (default 0.8) | no structural duplicate ≥ 0.8 outside the accepted rule |
| Step bindings, no network | `mvn test -Dcucumber.execution.dry-run=true` | `Tests run: 152` |
| One live feature | `mvn test -Dcucumber.features=classpath:tests/play_qa_api/<File>.feature` | green, or only known `@Bug`s |

`mvn test` without the profile runs **only** `RunnerForTest`, the live suite. With `-Pquality`, Surefire runs `**/*Test.java` and excludes `RunnerForTest`. Unit-test Allure output goes to `target/allure-results-unit`.

## What `mvn -Pquality verify` runs, in order

The phases are chosen so the fast gates fail first: JaCoCo, CRAP and CPD are bound to `prepare-package`, PIT to `integration-test`, and the mutation gate to `verify`.

| # | Phase | Gate | Tool | Bar | Report |
|---|---|---|---|---|---|
| 1 | test | Unit tests | JUnit 5 `*Test`, JaCoCo agent, AspectJ agent | all green | `target/surefire-reports` |
| 2 | prepare-package | Coverage report | JaCoCo `report` | | `target/site/jacoco/` (`jacoco.xml`) |
| 3 | prepare-package | **Crapper** | `tools/crap/Crap.java` | every method CRAP **< 10** | stdout table |
| 4 | prepare-package | CPD clone check | PMD CPD | no clone ≥ **85** tokens | `target/cpd.xml` |
| 5 | integration-test | Mutation run | PIT (`STRONGER` mutators) | PIT's own `mutationThreshold` / `coverageThreshold` of 90 | `target/pit-reports/index.html`, `mutations.xml` |
| 6 | verify | **Mutator** | `tools/pit/MutationGate.java` | **every** mutant `KILLED` | stdout |
| — | separate | **Dryer** | `tools/dryer/dryer-gate.sh` | no structural duplicate ≥ **0.8** | stdout |

A CRAP or CPD failure therefore stops the build before the slow PIT step starts.

### Scope

| Included | Excluded |
|---|---|
| `com.testFramework.core.*`, `com.testFramework.play_qa_api.*`, `com.testFramework.steps.play_qa_api.*` (every step class) | DTOs `play_qa_api.models.*`, `GoldenFile`, `*Test` classes, `support/*` (outside the targets), `RunnerForTest` |

The **only** PIT method exemption is the two rate-limit hooks `AccountsSteps.paceCreateUserScenarios` and `paceLoginScenarios`. They only call `BaseSteps.pause` with the server-limit constants. `pause` itself is unit-tested, and killing a mutant in the hooks would cost 15 s of sleep per run. The live suite proves them by never hitting a 429.

## Crapper

```
CRAP = CC² × (1 − coverage)³ + CC
```

CC is JaCoCo's per-method COMPLEXITY. Coverage is the INSTRUCTION coverage of the method. `Crap.java` prints every method sorted by score and marks failures with `<-- FAIL`:

```
    CRAP   CC    cov%  method
    12.0    3   20.0%  com.testFramework.….method(…)  <-- FAIL
```

Exit codes: `0` all methods below the threshold, `1` a method at or above it, `2` report missing or empty (did JaCoCo skip?).

How to fix a failure:
- Add tests that execute the method.
- Split it. At 100 % coverage CRAP = CC, so a method with **CC ≥ 10 must be split**.
- A method with CC ≤ 2 scores at most 6 even with no coverage, so CRAP does not replace a coverage check. PIT is the backstop.

## Mutator: PIT + MutationGate

PIT's percentage counts `TIMED_OUT`, `MEMORY_ERROR` and `RUN_ERROR` as detected. **Trust MutationGate, not PIT's `>> Killed (100%)` line.** MutationGate reads `target/pit-reports/mutations.xml` and requires every mutation to be `KILLED`. There is no allowlist.

| Status | Meaning | Gate |
|---|---|---|
| `SURVIVED` | a test gap: no test notices the change | fails immediately |
| `NO_COVERAGE` | no test runs the line | fails immediately |
| `NON_VIABLE` and other non-KILLED statuses | | fails immediately |
| `RUN_ERROR`, `TIMED_OUT`, `MEMORY_ERROR` | PIT itself failed to analyse the mutant | if **all** non-killed mutants are of this kind, PIT is re-run **once** (`mvn -B -ntp -q -Pquality -Djacoco.skip=true org.pitest:pitest-maven:mutationCoverage`) and the fresh report is judged with no further retry |

Each non-killed mutant is printed as `STATUS  Class.method:line  description`. Exit codes: `0` all KILLED, `1` otherwise, `2` report missing or without mutations.

How to fix a failure:
- Write a test that **observes** the mutated behaviour.
- If the mutant is equivalent, the code says the same thing twice, so rewrite it. Example: `Generator.randomFrom` uses a bounded stream because a mutated loop bound could only hang, never be killed.
- Delete dead code.

PIT settings that matter:
- `threads=1`. With 2 or more concurrent minions, about every second run lost a minion JVM ("Minion did not start or died during analysis"), which turned a random mutant into `RUN_ERROR`. This did not depend on the JDK, the AspectJ agent or the PIT version. Single-threaded, nine runs had no deaths, at a cost of about 1 extra minute.
- `timeoutConstant=20000`. A fresh minion cold-starts Rest Assured, Groovy and the AspectJ weaver. PIT's default 4 s allowance produced random `TIMED_OUT` results. A real infinite loop still times out, at 20 s.
- `avoidCallsTo` `io.qameta.allure`, `org.slf4j`.
- `src/main/java` must exist (it only holds a README). Without it PIT reports "no production code" and skips.

## CPD clone check

PMD CPD with `minimumTokens=85`, identifiers, literals and annotations ignored, test sources included, models excluded. It is an **extra exact-clone check and not ub-mode's Dryer rule**.

85 is calibrated. At 85, CPD still flags the copy-pasted create-user (99 tokens) and update-user (87 tokens) builder chains of the pre-dedup code. Remaining matches at 60–84 tokens are incidental, for example runs of one-line Convert / Save-field steps, RestHandler verbs and ApiPaths one-liners. Clear, local outliers are fenced with `// CPD-OFF` … `// CPD-ON` **plus a reason**. Examples are the "Generate X" steps in `CommonSteps`, the Convert / Save-field block in `MailSteps`, and the data tables in `RequestPinTest`. Fence them; do not raise the number.

On failure, the console and `target/cpd.xml` list both locations of every duplicate.

## Dryer

`tools/dryer/dryer-gate.sh` runs the real [unclebob/dryer](https://github.com/unclebob/dryer):

1. It installs Dryer at a **pinned commit** into `target/dryer/tool` (a git fetch and a venv with `tree-sitter`). This needs network the first time and **Python 3.11+**. The script exits 2 if neither `python3.13`, `python3.12`, `python3.11` nor `python3` is ≥ 3.11.
2. It runs `tools/dryer/test_dryer_gate.py` first, which proves that the wrapper **fails closed** on output it cannot parse.
3. `tools/dryer/dryer_gate.py` copies the framework sources into `target/dryer/stage`. Dryer skips anything under a `test` directory, and all code here is in `src/test/java`. The copy excludes `*Test.java`, `models/`, `GoldenFile.java` and `support/`. The script then runs Dryer at the threshold (default `0.8`).

**Accepted by rule, not by list:** a candidate pair is accepted when **both** sides are a Cucumber binding (`@Given/@When/@Then/@And/@But/@Before/@After/…`) whose body is a **single statement**. Cucumber needs one method per expression, and that one statement already calls the shared helper. The number of accepted pairs is printed. Every other candidate fails:

```
dryer: threshold 0.8; N single-statement Cucumber binding pair(s) accepted
DUPLICATE score=0.91
  src/test/java/com/testFramework/…/A.java:10-20
  src/test/java/com/testFramework/…/B.java:30-40
dryer: FAIL — 1 duplicate candidate(s) at or above 0.8
```

Exit codes: `0` clean, `1` duplicates, `2` setup or parse failure. Any Dryer output that the wrapper cannot fully parse is a failure, never a silent pass.

## Pins: refactor safety nets

Golden-master tests compare current behaviour with files in `src/test/resources/pins/`:

| Test | Golden | Pins |
|---|---|---|
| `steps/play_qa_api/StepCatalogPinTest` | `step-catalog.txt` | every step expression with its Java parameter types and class, and every `@Before` hook (value, order, method) |
| `steps/play_qa_api/RequestPinTest` | `requests.txt` | for every request-producing step, recorded by a local server: method, raw path, query, `Authorization` (absent / empty / value), `Content-Type`, `X-Request-ID`, the sorted JSON body with random Generator values normalized (`<email>`, `<username>`, …), the context keys added before the request, and what the step saved |

On a mismatch, `GoldenFile` writes the actual output to `target/pins/<file>`, so you can diff it against the golden. If a golden is missing, it is written from the current behaviour and the test **fails once**, so a new golden is always reviewed.

Rules:
- A pure refactor must leave both goldens byte-identical.
- An **intended** behaviour change updates the golden in the **same commit**, and the message says why.
- Updating a golden only to turn a red pin green is forbidden.

## Offline unit tests

Every framework class and **every step class** has an offline test:

| Area | Tests |
|---|---|
| core | `RestHandlerTest`, `GeneratorTest`, `PropertyHandlerTest` |
| play_qa_api | `ApiPathsTest`, `UserFixturesTest` |
| steps | `BaseStepsTest`, `AccountsStepsTest`, `CommonStepsTest`, `MailStepsTest`, `HealthAndOptionsStepsTest`, plus the two pin tests |

Helpers in `src/test/java/com/testFramework/support/`:

| Helper | Use |
|---|---|
| `Fake` | Canned responses and DTOs from single-quoted JSON: `Fake.json`, `response(status, body, headers…)`, `jsonResponse`, `dto(Type, json)`, `with(json, path, value)`, `without(json, path)` |
| `StepContext` | JUnit extension (`@ExtendWith(StepContext.class)`). It runs each test in scenario `"unit"` with a clean `ScenarioContext`. `StepContext.failsWith(prefix, step)` asserts that a step fails as an **assertion** with a given message, not as an NPE or cast error |
| `AllureFixture` | `AllureFixture.nameAfter(body)` runs code inside a captured Allure fixture and returns the fixture's final name. Used to test hook renaming (`pause`, `before`) |
| `LocalBaseUrlServer` | A JDK `HttpServer` on a free localhost port, published as the `baseUrl` system property, so every `RestHandler` created meanwhile talks to it. `close()` restores the previous `baseUrl`. `reply` / `replyJson` write JSON replies |

A typical assertion-step test:

```java
@ExtendWith(StepContext.class)
class HealthAndOptionsStepsTest {
    private final HealthSteps health = new HealthSteps();
    private final BaseSteps ctx = new BaseSteps();

    @Test
    void healthStatusOkNeedsStatusOkAndANonBlankTime() {
        ctx.save("down", dto(HealthResp.class, with(HEALTH, "status", "'down'")));
        failsWith("expected: <ok> but was: <down>", () -> health.assertHealthStatusOk("down"));
    }
}
```

## Workflow for a change

1. **Framework logic** (core, ApiPaths, UserFixtures, BaseSteps, step bodies): write the failing `*Test` first, then make the smallest change.
2. **Step-layer refactor:** check that the pins cover the area, change the structure, and prove nothing changed with the pins, a dry run, and one affected live feature.
3. **New scenario:** the live API is the code under test. If it fails because the server is wrong, tag it `@Bug` and report it.
4. Run `mvn -Pquality verify` and `tools/dryer/dryer-gate.sh`. CI runs both in `quality.yml` (see [[CI-CD]]).

## Claude Code agents and the ub-mode skill

Definitions are in `.claude/agents/` and the skill is in `.claude/skills/ub-mode/SKILL.md`. Every ub-* agent reads the skill first.

| Agent | File | Phase | Writes |
|---|---|---|---|
| `ub-implementer` | `ub-implementer.md` | First Make it Work: test-first changes, new steps, fixes in core / RestHandler / BaseSteps / Generator | code |
| `ub-refactorer` | `ub-refactorer.md` | Refactoring: pin, then restructure, then prove (dedupe, split CRAP ≥ 10, delete dead code) | code |
| `ub-gatekeeper` | `ub-gatekeeper.md` | Then Make it Right: runs every gate and reviews the diff rule by rule | nothing, reports only (Read / Grep / Glob / Bash) |
| `ub-scribe` | `ub-scribe.md` | Practice: action log, glossary, small why / what / proof commits, worktree cleanup | docs and git only |
| `senior-test-engineer` | `test-engineer.md` | Test design, scenarios, bug reports. Follows ub-mode for code changes | code and features |

The skill and agents keep the action log and glossary in `docs/ub-mode/log.md` and `docs/ub-mode/glossary.md`. `docs/` is git-ignored, so these files exist only locally.
