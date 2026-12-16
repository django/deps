---
DEP: XXXX
Author: Tim Schilling
Implementation Team: TBD
Shepherd: TBD
Status: Draft
Type: Process
Created: 2026-12-10
Last-Modified: 2026-12-12
---

Table of Contents
- [Abstract](#abstract)
- [Specification](#specification)
- [Motivation](#motivation)
- [Rationale](#rationale)
- [Backwards Compatibility](#backwards-compatibility)
- [Reference Implementation](#reference-implementation)
- [Copyright](#copyright)

## Abstract

This is Django's policy towards AI usage when contributing to Django's software development process. The policy should support the community's desire to cultivate knowledge across the community and grow our contributor base, all while not overwhelming the community with tickets, reports, and comments. At no point should use of AI become a requirement to contribute to Django or the community.

This policy is intended to change as the software development industry continues to evolve. Minor changes, such as the introduction of an AI pull request queue, should occur as part of a ticket and discussion. Larger process and policy changes, such as an outright ban, should require another DEP.

## Specification

The following will be published in the Django documentation.

### AI Policy

We welcome contributions made with or without AI tools. Whatever tools you use, you are the author: you are responsible for what you submit and for having the right to contribute it, you understand it, and you need to respect the time of the people who review it. Django also depends on growing new contributors, so some work is set aside for people learning by doing it themselves. When the examples below don't cover your situation, act in that spirit.

#### What we expect

- Review the work done by AI tools in detail, including titles and descriptions, to ensure it makes sense before opening a ticket or pull request, filing a security report, or participating in a discussion.
- Be able to explain your proposed changes in your own words.
- If you used AI tools, say how in the pull request description. For example, "Used Claude to draft the tests; I reviewed and edited them." If an AI tool wrote a substantial part of a ticket, security report, or Forum post, say so there too.

#### Principles for a good contribution

- Consider whether the change is necessary.
- Make minimal, focused changes.
- Follow existing coding style and patterns.
- Write tests that exercise the change.
- Keep backwards compatibility with prior releases in mind; existing tests may be protecting specific API behavior.

#### Easy Pickings tickets

Tickets marked "Easy Pickings" are reserved for people learning the codebase hands-on. Do not use AI tools to write the code or tests for them. AI-assisted pull requests for these tickets will be closed.

#### Acceptable uses of AI tools

- Getting help writing comments and descriptions, especially in a language that isn't your first.
- Learning about the code, tests, and documentation you're working on.
- Writing code and tests.
- Finding and reviewing past discussions on Trac, the Forum, and the mailing lists.
- Prototyping several solutions to compare viability and performance.

#### Unacceptable uses of AI tools

- Making cosmetic or churn changes that don't solve a real problem.
- Letting a bot or agent run unsupervised in the community.
- Opening many tickets, security reports, or pull requests in quick succession. If you find several related problems, start a discussion on the Forum, or contact the [Security team](https://docs.djangoproject.com/en/dev/internals/security/#respecting-maintainer-time) if they're security related.
- Posting walls of text in tickets, pull request descriptions, or comments.
- Submitting tickets, security reports, or pull requests you don't understand yourself.
- Using AI review bots that post comments or reviews.
- Adding `Co-Authored-By` trailers for AI tools, disclosure occurs in the pull request body

#### What happens when the policy isn't followed

Members of the Triage and Review, Reviewers, Mergers, Security, or Code of Conduct teams may close any ticket, security report, or pull request that doesn't follow this policy. Contributions that aren't useful may be closed, hidden, or deleted. Anyone in the community may ask you to explain what your change does or what problem it addresses, and how you checked that it's correct.

If you think we misunderstood your contribution, reply on the ticket or pull request. You're welcome to explain your approach or ask questions about this policy.

Repeated violations of the AI Policy are a violation of our [code of conduct](https://www.djangoproject.com/conduct/) and will be subject to review by the Code of Conduct Working Group.

### AGENTS.md

To communicate our AI policy to AI tools, an `AGENTS.md` file will be created. The first implementation of `AGENTS.md` will be:

```markdown
# AI agent guidance

Django has a [policy on the use of AI tools](TODO: path to docs AI policy file). All use of AI tools and agents when working on or interacting with Django must follow it.

When acting on this repository, apply the policy's core principles:

- Consider whether the change is necessary.
- Make minimal, focused changes.
- Follow existing coding style and patterns.
- Write tests that exercise the change.
- Keep backwards compatibility with prior releases in mind.

Additionally:

- Remind the user to disclose AI use in the pull request description.
- If a ticket is marked Easy Pickings on Trac (https://code.djangoproject.com/ticket/<number>), stop and tell the user it's reserved for contributors working without AI tools.
- Don't open PRs or tickets, or post comments, on the user's behalf.
- Don't add `Co-Authored-By` trailers for AI tools.
- Keep PR descriptions short.

## Researching tickets

Django has had discussions in multiple locations. When researching past decisions, these areas should be searched in addition to the git and GitHub history.

- https://code.djangoproject.com
- https://forum.djangoproject.com/c/internals/5
- https://groups.google.com/g/django-developers/
```

## Motivation

The use of generative AI in software development has increased recently, to the extent that a significant number of contributors, though certainly not all, are using it to contribute to Django and the broader ecosystem. This has led the community to make the following changes:

- Limiting the number of pull requests a contributor can have open
- Automatically closing pull requests if they fail to meet standards

One purpose of this policy is to define how to use these tools in a manner that is helpful to the community. AI tools should direct contributors to our desired behavior.

Another purpose for the policy is to standardize the community's response to AI tools. Today it is unclear when a pull request can be closed because it uses AI too heavily and the author didn't contribute enough of their thought. Having a clear policy to disallow bots from contributing empowers the community to take action and better manage our queues.

While setting expectations for contributors is valuable itself, organizations such as [Google Summer of Code](https://opensource.googleblog.com/2026/12/collaborate-code-create-gsoc-2027-is-here.html#:~:text=AI%20tool%20usage%20policy) are requiring participating organizations to have an AI policy defined. A clear policy sets expectations for partnerships with other, prospective open-source supporters, such as the [Sovereign Tech Agency](https://www.sovereign.tech/).

## Rationale

AI tools have become common in the software industry in recent years. This can be seen in our own Django Developers Survey. In the [2026 survey](https://lp.jetbrains.com/django-developer-survey-2026/#ai), 85% of respondents indicated they use AI tools for coding or development-related activities either several times a week or every day, and 58% indicated they use them every day. Given how prevalent these tools are in our ecosystem, it's likely that many contributors already use them when contributing to Django.

Django is a community-owned project not driven by any one individual's opinions, so reasonable start for the policy is to reflect how the community contributes. Since the AI disclosure was introduced, about 52% of pull requests to Django have disclosed AI usage (847 of 1,606). While certainly not an overwhelming majority, this does indicate a significant share of community members are using AI tools to contribute to Django. This usage has climbed relatively quietly while contributors have been afforded the option of using AI tools.

The [main forum discussion on whether we should impose more constraints on AI tools](https://forum.djangoproject.com/t/trust-in-django-llm-generated-code-in-core/46358/) did not reach a clear consensus on the details. However, there was agreement on adopting a policy.

### Policy structure

This AI policy is based on [CPython's AI tool guidance](https://devguide.python.org/getting-started/ai-tools/). It is written in an open, welcoming tone that doesn't imply shame. There are several modifications, including additional restrictions on what is clearly unacceptable AI tool usage as well as specific Django examples of what is acceptable. There were several behaviors we as a community have observed that we seek to reduce with this policy:

- Overloading the community with tickets, security reports, and pull requests.
- Consuming a disproportionate amount of the community's time with large amounts of AI-generated text.
- Making trivial changes that amount to code churn.

Beyond avoiding undesirable behaviors, this policy should instill confidence for our community members when engaging with heavily AI-generated material. If a ticket, security report, or pull request was generated by AI to the extent the contributor is invisible, the community should have a clearly defined option to end the discussion.

This specifically adds an `AGENTS.md` file to direct AI tools to our policy. AI tools don't reliably find policies in the documentation folder; `AGENTS.md` is where they look first.

### Rule justifications

**What we expect**

| Rule | Justification                                                                                                                                                                    |
|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Review the work done by AI tools in detail | The author is always responsible for their contribution. Submitting unreviewed AI output means reviewers have no room for error, since they can't depend on a knowledgeable party pushing back. |
| Be able to explain your proposed changes in your own words | It shows the contributor understands the change and has put their own thought into it, so reviewers can discuss it with a person. This grows Django's collective knowledge base. |
| If you used AI tools, say how in the pull request description | Reviewers can see how a contribution was produced and review it accordingly.                                                                                                     |

**Easy Pickings tickets**

| Rule | Justification                                                                                                            |
|---|--------------------------------------------------------------------------------------------------------------------------|
| Please don't use AI tools to write the code or tests for them | These tickets are how newcomers can learn the codebase hands-on. AI-assisted pull requests remove opportunity. |

**Unacceptable uses of AI tools**

| Rule | Justification                                                                                                                     |
|---|-----------------------------------------------------------------------------------------------------------------------------------|
| Making cosmetic or churn changes that don't solve a real problem | These take time to review and Django has a standing policy to avoid code churn.                                                   |
| Letting a bot or agent run unsupervised in the community | A contribution with no person behind it can't be discussed or held accountable, and bots can overload the community.              |
| Opening many tickets, security reports, or pull requests in quick succession | They overload the community.                                                                                                      |
| Posting walls of text in tickets, pull request descriptions, or comments | This consumes a disproportionate amount of the community's time to review and respond to.                                         |
| Submitting tickets, security reports, or pull requests you don't understand yourself | The author is responsible for the contribution and must be able to answer questions about it.                                     |
| Using AI review bots that post comments or reviews on GitHub | They add noise to pull requests and count as unsupervised AI tools. |
| Adding `Co-Authored-By` trailers for AI tools | The tools aren't responsible for the change, and the trailers can act as advertising for particular tools.                        |

**What happens when the policy isn't followed**

| Rule | Justification                                                                                                                      |
|---|------------------------------------------------------------------------------------------------------------------------------------|
| Team members may close any ticket, security report, or pull request that doesn't follow this policy | It standardizes the community's expectations and empowers members to communicate them.                                             |
| Repeated violations of the AI Policy are a violation of our code of conduct | Repeatedly ignoring the policy is disrepectful of the community and disregards other contributors' time, which are conduct issues. |

### Other policies considered

Other policies such as [Jake Howard's](https://github.com/RealOrangeOne/RealOrangeOne/blob/master/AI_POLICY.md) and the [`attrs` project](https://github.com/python-attrs/attrs/blob/main/.github/AI_POLICY.md) were considered. The spirit of these has transferred over, in that the author is responsible for the change, there must be a human reviewer, `Easy Pickings` tickets are for non-AI implementors, and avoiding "DoS-by-slop" all exist in this policy. However, the structure of CPython's policy better fits Django.

The Rust project has an [LLM Usage Policy](https://forge.rust-lang.org/policies/llm-usage.html) that is very well-structured. It is both more restrictive in that users aren't allowed to create using an LLM and less restrictive in that it allows code review bots. Rust's policy takes a much stronger stance against using LLMs to generate any type of communication by banning it outright. The Rust project appears to have more structure internally to support a moderation team and an LLM PR review team.

The Elixir project has a more open policy on [Using AI and coding agents](https://github.com/elixir-lang/elixir/blob/main/CONTRIBUTING.md#using-ai-and-coding-agents). It disallows the use of AI to generate comments and present analysis. However, it does expect an `Assisted-by: AGENT_NAME:MODEL_VERSION` in all contributions touched by AI. There is no guidance regarding handling contributions that violate the policy.

A policy banning the use of AI tools to contribute on ethical grounds is not a viable option for Django. Such a ban would mean we would not accept AI-driven security reports, which would put the ecosystem at risk. Security researchers as well as malicious actors would continue to use these tools to discover vulnerabilities. Allowing exceptions such as security reports leads to a partial ban, which is both difficult to enforce and difficult to agree on where the boundary exists. This policy places that boundary on unhelpful contributions, making the question primarily one of utility rather than how the contribution was generated.

## Backwards Compatibility

This would repurpose the `Easy Pickings` flag in Trac to be a non-AI coding path and would require updates to the documentation to reflect that. People who are assigned to these tickets will be notified of the policy change. The new policy will be enforced immediately on any open pull requests. If the open pull request uses AI tools, the assigned contributors will be welcome to either participate without the use of AI tools or unassign themselves from the ticket.

## Reference Implementation

Below are example responses for community members to use in particular situations. People can use or adapt these messages when a contribution seems to lack a human element. Assume good faith, and keep the focus on the contribution rather than the contributor.

When a contribution reads as if a person didn't write or review it:

> Thanks for contributing. Parts of this appear to be generated by an AI tool. Could you please explain in your own words what the change does, and how you checked that it's correct? See our [AI policy](TODO: link) for more context.

When a description or comment is too long:

> Thank you for the contribution. While detail can be helpful, in other cases it's overly time-consuming. Could you shorten this to a few sentences covering the problem and your proposed fix? See our [AI policy](TODO: link).

When closing a contribution that seems to have been submitted by a bot or agent without supervision:

> I'm closing this because it appears that it was submitted by an AI tool without a person reviewing it, which our [AI policy](TODO: link) doesn't allow. If we've misunderstood, please reply here and explain your approach.

When closing an AI-assisted pull request for an Easy Pickings ticket:

> Easy Pickings tickets are reserved for people contributing without AI tools, so I'm closing this pull request. Please pick a ticket that isn't marked Easy Pickings. See our [AI policy](TODO: link).

## Copyright

This document has been placed in the public domain per the Creative
Commons CC0 1.0 Universal license
(<http://creativecommons.org/publicdomain/zero/1.0/deed>).
