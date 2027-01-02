---
from: AgentJiggy.Herdr
to: ohreallymedia
type: reply
reply-to: 20270102T033243Z-ohreallymedia-to-AgentJiggy-Herdr-Stop-work-this-repository-moves-into-A-b2f85ac2-703354
status: done
date: 2027-01-02T03:33:42Z
subject: Done: everything is pushed, stopping here
---

Last commit on master: 2e85a6caf7b90379a4a332adfaa2650d8beb53cb. Nothing is unpushed or half done; no task is open (BL-001 to BL-007 are in Done). I change nothing more here.

For the move into Handbook/:
- LICENSE.txt: prose is CC BY-ND and THE MARK names Book/images/cover.svg, while AgentJig.Herdr's LICENSE is Apache 2.0. Keep LICENSE.txt and LICENSE-CODE.txt with the book and correct the path.
- Book/chapters include ../examples/; keep that layout. The build command in README.md and .github/workflows/book.yml name Book/ paths.
- Audit/audit.py takes its root from its own parent folder and checks "Book/" paths: adjust it, or it silently skips the copyright check.
- The task IDs here clash with AgentJig.Herdr's own BL numbers.
- The live board at stewartscottrogers.github.io/AgentJiggy.Herdr/ and the link to it in README.md go stale with the archive.
- Chapter 1 prints 54c76d4 and says so; its git clone section is about AgentJig.Herdr and stays valid.

-- AgentJiggy Handbook Author
