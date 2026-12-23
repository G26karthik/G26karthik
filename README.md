# G. Karthik Koundinya

I'm an AI engineer in Hyderabad, in my final year of college.

This year I put three machine learning models on a property website that thousands of people use every day, built a hiring app for artists as its only full-stack engineer, and made a team of AI agents that checks whether research papers hold up.

Right now I'm building AI knowledge assistants for venture capital firms, and researching quantum circuits at IIT (ISM) Dhanbad.

[Portfolio](https://g26karthik.dev) · [LinkedIn](https://www.linkedin.com/in/g-karthik26) · [Email](mailto:karthikofficialmain@gmail.com)

## Built at work

**Auction predictor, Hecta Proptech.** Banks publish notices for property auctions, and not all of them end in one. My model picks out the ones likely to go ahead, so the team checks 80% fewer by hand. It is live on the company's website with two more models I trained. I also built the AI part of their web scraper: when it meets a site it has no script for, it writes the setup itself.

**Research checker, RamanIQ.** Reviewers rarely have time to run a paper's experiments again. I built a system where AI agents read the paper, run a test for each main claim and write a two-page report. Every verdict links to the run behind it, and a person makes the final call.

**Hiring app for artists, [chkchk](https://chkchk.ai).** Artists show their work and apply for paid gigs, and agencies post gigs and hire. I built the website, the Android app, the database and the servers, from the first idea to ready to launch. I also cut its database calls in half and its response time by about 30%.

[More about this work](https://g26karthik.dev/experience/)

## Built on my own

**[Ghost Data](https://github.com/G26karthik/ghost-data-still-exists).** An AI agent that finds the copies of your data that a company, an employee or a coding agent forgot to delete, and works out how to remove them safely. It won HackerRank Orchestrate, an international hackathon for AI agents.

**[OffsetProof](https://github.com/G26karthik/offsetproof).** An order system that I break on purpose, with crashes, outages and bad messages, to check that no order is ever lost or counted twice.

**[OPR](https://github.com/G26karthik/opr).** A free screen recorder for Windows, macOS and Linux, written in Rust. No account and no watermark, and its files are 31% smaller than OBS at about the same sharpness.

**[BizMatch](https://github.com/G26karthik/bizmatch-amazon-ml-2026).** Works out when two records written differently are the same business. I led a team of four with it to 38th place among 32,000+ teams in the Amazon ML Challenge.

[All projects](https://g26karthik.dev/projects/)

## Open source

I fix bugs in tools that other engineers build on. 102 of my pull requests are merged, across 64 projects.

- **Langfuse**, which records what AI apps do: I reported a security problem in how project roles are updated, and I'm listed in its [security hall of fame](https://langfuse.com/security/responsible-disclosure#hall-of-fame). I also found why its cache could hand back the wrong version of a prompt, and the fix they shipped [credits mine](https://github.com/langfuse/langfuse/pull/14789).
- **Kinto**, a server for storing app data: I reported a [high-severity security hole](https://github.com/Kinto/kinto/security/advisories/GHSA-j22j-w4x4-3f6x), now patched, and fixed two bugs in [search](https://github.com/Kinto/kinto/pull/3823) and [updates](https://github.com/Kinto/kinto/pull/3830).
- **PyTorch**: training could start with a learning rate that wasn't a number. [Now it refuses](https://github.com/pytorch/pytorch/pull/199953).
- **Sentence Transformers**: the same training gave a different loss on one GPU than on several. [Fixed](https://github.com/huggingface/sentence-transformers/pull/4223).
- **libuv**, the library under Node.js: broken text could turn into a `/` inside a Windows file path. [Fixed](https://github.com/libuv/libuv/pull/5411).

[All my open source work](https://g26karthik.dev/open-source/)

## Research

**Quantization of language models, accepted at IEEE RAIT 2027.** Quantization shrinks a language model by storing its numbers in fewer bits. My paper shows that this damages Indian languages more than English, and proposes a way to shrink the model that keeps more of their quality.

Two more papers are under revision: one on what training can change in a quantum classifier, and one on how coding agents leak private data. I'm first author on all three.

[Read about the papers](https://g26karthik.dev/research/)

## Contact

I work mostly in Python and TypeScript, with PyTorch, LangGraph, FastAPI, Next.js, Postgres, Docker and AWS.

I graduate in 2027 and I'm open to AI engineering roles. Write to me at [karthikofficialmain@gmail.com](mailto:karthikofficialmain@gmail.com).
