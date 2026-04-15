## General Remarks

* You must choose a homework assignment from the options found [here](Assignments-2026)
* **The primary focus of grading is the quality of your test suite**; contract implementation itself is secondary.
* The assignment is normally done in **teams of two** but single-player-mode is also allowed.
* You may use AI coding assistants (GitHub Copilot, ChatGPT, Claude, etc) for all parts of the assignment — but you must understand and be able to explain everything you submit (see AI Policy below).
* You will have an **oral defence** where you present and explain your work.
* Naturally, you can submit your homework in Hungarian, but we do accept English, too.


## Assignment Requirements

> [!IMPORTANT]
> Your assignment repository must contain the following:
>
> 1. **Smart contract / chaincode implementation**
>    * Must compile and be functionally correct.
>    * Must conform to the interface code provided in the template repo.  Do **not** modify the given interfaces.
>
> 2. **Comprehensive test suite**
>    * Written in the standard testing framework for the platform (Forge tests for Ethereum written in Solidity; appropriate mocking + test framework for Fabric) – you will get skeleton code for this in the repo templates.
>    * Must cover all specified contract functions, including edge cases, revert conditions, access control, and state transitions.
>    * **The test suite is the primary deliverable of this assignment** — see Evaluation below.
>
> 3. **Frontend / dApp**
>    * Any (web-based, mobile, command-line, etc) frontend that connects to your smart contract.
>    * All core contract functions should be callable from the frontend.
>    * The app should demonstrate a working end-to-end flow: connect wallet → interact with contract → see results.
>    * Functionality matters, design polish does not (but you are more than welcome to make it pretty).
>    * Deployment to a public testnet (eg Sepolia) is **not required** — a local Anvil node or local Fabric network is sufficient.  However, Testnet deployment for Ethereum is a nice bonus and a satisfying exercise.
>
> 4. **Documentation** (in a `docs/` directory)
>    * **Test plan:** Explain your testing strategy — what categories of tests you wrote and why, what boundary cases you identified, what kinds of faults your suite aims to catch.
>    * **Implementation notes:** Document your implementation, especially any ambiguities in the spec and how you resolved them.  Document significant design decisions and trade-offs.
>    * **AI tool disclosure:** List which AI tools you used and for what purpose (eg ‘Used Claude for initial contract scaffolding; used Copilot for test boilerplate’).  This section is **mandatory** even if you used no AI tools — in that case, state so explicitly.


## Evaluation

Your test suite will be evaluated using **mutation testing**.  We maintain a reference implementation of each assignment.  From it, we derive a set of **mutants** — versions of the contract with exactly one deliberate fault each.  Your test suite is run against every mutant.  A mutant is ‘killed’ if at least one of your tests fails when run against it.  We will not publish the mutant sets.

Mutants are divided into two groups:

* **Group 1 (core logic):** Faults that break fundamental, clearly specified behavior.
* **Group 2 (edge cases & robustness):** Faults that break subtler behavior — boundary conditions, access control nuances, state transition edge cases.

**Both** of the following thresholds must be met for acceptance:

* **≥60%** of Group 1 mutants killed
* **≥85%** of all mutants (Group 1 + Group 2) killed

> [!NOTE]
> Your test suite must work against the provided interfaces — not against hardcoded paths to your own implementation.  The template repo structure enforces this.


## AI Policy

AI tool usage is **permitted** for all parts of the assignment (implementation, tests, frontend, documentation).  However:

1. **Disclosure is mandatory** (see Documentation requirements above).  Omitting this when AI tools were used is an academic integrity violation.
2. **You are the engineer, not the AI.** AI-generated code often contains subtle logic errors and missed edge cases.  The point of this assignment is that you apply your own judgment to verify correctness through testing.
3. **The defence will assess your understanding.** ‘The AI wrote it’ is not an acceptable answer.


## Solidity Specifics

For Solidity-based projects, use the [Foundry](https://www.getfoundry.sh/) framework.  The Forge project should include the contract(s) and the corresponding test cases written in Solidity using the Forge standard library.

Recommended frontend stack (suggestion, not mandatory): React + TypeScript + Viem/Wagmi.


## Hyperledger Fabric Specifics

For Fabric chaincode, we recommend using [Visual Studio Code](https://code.visualstudio.com).  We also have good experience with Spydra’s [Hyperledger Fabric Debugger](https://marketplace.visualstudio.com/items?itemName=Spydra.hyperledger-fabric-debugger) plugin.

**Unit testing using mocks is required.**  Transaction-data-based end-to-end integration tests should only be used to demonstrate more complex features/interactions.

If you have trouble installing the environment, contact the HF support channel (**preferred**) or Bertalan Zoltán Péter `<bpeter@edu.bme.hu>` directly.


## Timeline

| Date | Milestone |
|------|-----------|
| April 16 | Rules and assignment specs published |
| April 21 – May 28 | Working period |
| **May 28** | **Submission deadline** (final commit on main branch) |
| June 1–5 | Defence sessions |
