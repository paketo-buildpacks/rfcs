# Create a Paketo AI Usage Policy

## Summary

This RFC proposes a project-wide AI usage policy for Paketo Buildpacks. The policy sets expectations for contributors who use AI tools and gives maintainers a shared basis for reviewing their work. It does not ban AI tools, and it does not require them. That is a choice left up to the individual.

The policy will live in the community repository and be approved separately by the steering committee and maintainers.

## Motivation

AI tools are part of many contributors' workflows now, and that is unlikely to go away. The open source world is starting to see anti-patterns develop: pull requests that look plausible but that the submitter cannot explain, agent-written comments that add noise to a review, and maintainers spending time on changes that were never verified. We have good contribution guidelines, a CLA, and a Code of Conduct, but none of them say what we expect from contributors when AI is involved.

That gap creates two problems. Contributors do not know how to politely interact with the project when using AI tools, and maintainers have no guidelines to point to when a contribution is problematic. A short policy shows contributors how to interact with the project and lets maintainers protect their time. A policy also protects the Paketo community by clarifying the social relationships that we, the community, desire to retain as human-to-human interactions (i.e., the cases where AI shall not be used).

## Detailed Explanation

The policy covers six areas:

- Accountability. A human signs the CLA and takes responsibility for every contribution. An AI agent cannot do either.
- Quality. Every contribution is judged against the same bar, regardless of the tools used. That includes code, tests, documentation, commit messages, commit history, and pull request descriptions.
- Transparency. Contributors disclose AI involvement in the pull request description, including the tool and what it did. AI tools are not listed as co-authors.
- Communication. Contributors talk to maintainers themselves. Agents do not post comments, reviews, or RFC feedback on a person's behalf. Open source is a community activity, and we want to engage with other humans.
- Enforcement. Maintainers can ask for disclosure, ask a contributor to explain a change, request quality improvements, close low-quality or out-of-scope contributions, and block spam. The Code of Conduct applies throughout.
- Scope. This policy is for the Paketo Community. It's intended to represent our needs only.

The policy will open with a TL;DR and then explain each point. The policy text is not included in this RFC. It will be submitted as `AI-POLICY.md` in the `paketo-buildpacks/community` repository in a separate PR and reviewed as a separate document. Project repositories will link to it from `AGENTS.md` rather than keeping a copy.

## Rationale and Alternatives

1. Do nothing. That leaves contributors guessing and maintainers improvising. It also makes it harder to push back on a low-quality contribution, because there is no shared standard to point to. We could try to rely on the existing contribution guidelines and Code of Conduct. They cover quality and behavior, but they do not address disclosure, agent communication, or what accountability means when a tool produced part of the work. The policy fills that gap without replacing them.

2. Ban AI-assisted contributions. We cannot control what a contributor runs on their own computer, so a ban would be difficult to enforce. It is also unclear whether a ban would address the real problems. It risks alienating people in our community, which runs counter to our Code of Conduct.

3. Include the full policy text in this RFC. The main reason not to do that is that the policy should live in the `paketo-buildpacks/community` repository, not in the `rfcs` repository. Putting it here would reduce the number of votes to one. The implementation could copy it from the RFC to the community repository, but it would still exist in the `rfcs` repository too. That could be confusing, especially if the policy evolves.

## Implementation

1. Add `AI-POLICY.md` to `paketo-buildpacks/community`. This is the canonical version. Project repositories link to it instead of carrying their own copy.
2. Put the policy to a separate vote of the steering committee and all maintainers. This is the same voting body as a project-level RFC, and the vote requires a 2/3 supermajority of binding votes in favor. If the vote fails, the policy can be reworked until a passing vote is achieved.
3. Add a short, tool-agnostic `AGENTS.md` to project repositories. Seed it in `community` and `rfcs`. Add `AGENTS.md` to `github-config` so it is synced to the implementation, language-family, and builder repositories. For repositories not covered by the sync, we'll manually PR `AGENTS.md` into them.
4. Add a short prompt to the pull request template in `paketo-buildpacks/.github` that links to the policy and asks contributors to include the same disclosure line used in `AGENTS.md` when AI was used.
5. Announce the policy in a blog post and on Slack.

The `AGENTS.md` file will point agents to the policy and give a few brief instructions: disclose AI use, do not post as the human, keep changes focused, run the relevant tests, and leave the disclosure for the human to review before submitting. It will not name a specific vendor or agent.

The `github-config` sync currently copies directories, not root-level files. The implementation will need to extend the sync action so that `AGENTS.md` can be placed at the root of each repository. The sync covers most buildpack repositories, but not all of them. Repositories outside that sync, including the older pipeline-builder repositories and the org-level `.github` repositories, will need `AGENTS.md` added directly. A follow-up issue will track those repositories.

## Prior Art

Several projects have published similar policies. The [attrs AI policy](https://github.com/python-attrs/attrs/blob/main/.github/AI_POLICY.md) requires a human to own the copyright, forbids AI co-authors, and bans bot-like behavior. [Django's AI-assisted contributions policy](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/submitting-patches/#ai-assisted-contributions) requires disclosure, review, and verification, and does not allow automated AI reviews on its pull requests. [Rust's LLM usage policy](https://forge.rust-lang.org/policies/llm-usage.html) allows some uses with disclosure and bans LLM-created comments and documentation. The [AGENTS.md](https://agents.md/) convention is also becoming a common way to give coding agents repository-specific instructions.

Paketo's policy borrows the parts that fit: human accountability, a fixed quality bar, disclosure, and limits on agent-to-human communication. It does not copy the more restrictive rules, such as banning AI-created code or requiring a reviewer to opt in before an AI-assisted pull request is opened.

## Unresolved Questions and Bikeshedding

- This proposal puts AI disclosure in the pull request description and leaves commit messages to the existing quality bar. Should commit messages also include a disclosure line?
- How should the project handle pull requests opened and driven by an agent with no human in the loop? The policy requires a human to be accountable, but maintainers may want a specific rule for closing these.
