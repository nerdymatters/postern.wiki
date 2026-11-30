# The story of Postern

Postern began with a question a restaurant operator could ask after posting a new staff policy: who has opened it, and who still needs a reminder? Staff already had phones and Google accounts. The operator wanted them to open a bulletin without having to send everyone the original file.

## Where the name came from

The founder remembers asking ChatGPT for help naming the project. The original brainstorm has yet to turn up, but the next conversation survives. On September 18 the founder put two names to Claude: “Postern or Atrium? Which one is cooler?” Claude chose **Postern**. An atrium suggested an open gathering place. A postern, the small secondary gate in a fortified wall, gave a private entrance a name and a story. Claude thought people might need help pronouncing it, but found the image a good fit for controlling access. The exchange records a choice between two candidates. Who first suggested each word is still an open question.

## The first reading room

The September 19, 2026 design already called the product Postern. An administrator would post a PDF or photos. Someone on the roster could sign in on a phone and see pages stamped with their email and the time. If a screenshot traveled, the stamp would travel with it. The original stayed in the publisher’s keeping. An administrator could see which accounts had opened the bulletin. Whether someone understood it was a different question, one the later training quizzes would help answer.

The team packaged the first pilot, v0.1.0, on September 22. Training progress and private video followed that month. October brought chapter quizzes. By the time v0.16.0 became the first public source release on October 26, the project had grown from posting bulletins to teaching and assessing staff. [First public source snapshot](https://github.com/nerdymatters/postern/tree/8cde01b)

## How the roadmap changed

| When | What changed and why |
|---|---|
| October 26–28, 2026 | The roadmap gave “a Postern” a second meaning: a private space that an owner could share with a particular audience. Accounts, profiles and **My Posterns** followed. The account service passed a controlled production pilot on October 28. A new account still needed an invitation to enter a private space. |
| November 1–16 | Load on the office Mac made server efficiency urgent. The team moved training-history processing into Rust. On November 10 the owner put Linux and content inside private spaces ahead of the rest of the Rust migration: an outside customer needed somewhere to run Postern and something to share there. The Rust pilot reached its checkpoint on November 16. |
| By November 29 | The team had tested invitations, membership and selected content flows in isolation. A first Linux rehearsal on physical standby hardware exposed a filesystem issue and passed after a fix. A supported Linux production rollout and hosted private spaces still had work ahead of them. The owner put cloud provider selection last so earlier work could target ordinary Linux. |

This snapshot records the direction as of November 29, 2026. Later decisions and deployment evidence belong in the [living roadmap](https://github.com/nerdymatters/postern/blob/main/ROADMAP.md) and [release notes](https://github.com/nerdymatters/postern/blob/main/CHANGELOG.md).

## The moonshot

Imagine an owner who keeps a manual on a company server and a folder of working files on a laptop. A colleague needs the manual. An AI assistant needs to look up one approved procedure. The ambition is for the owner to use the same Postern to grant each of them exactly that access, see who used it, and revoke it when the work ends. The assistant would have its own name, owner and permissions. The folder could stay on the laptop.

The roadmap lays out those ideas in stages. M3 proposes read-only access for named agents. M4 proposes a client for sharing a selected device folder. M5 asks whether a host could admit someone to a live screen session. M6 asks whether a person or agent could run one owner-approved job with a time and resource budget. Each step extends the question behind that first bulletin: who may do what here, and what record will the owner have afterward? [November roadmap and milestone criteria](https://github.com/nerdymatters/postern/blob/c05e058/ROADMAP.md)