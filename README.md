# mit-cs-knowledge

A portable agent skill that carries the core of MIT's Course 6-3 computer science curriculum: sixteen subjects, each distilled into one reference file an AI can load on demand.

Subjects: intro Python, single and multivariable calculus, discrete math, fundamentals of programming, linear algebra, intro and advanced algorithms, probability and statistics, computation structures, low-level C and assembly, software construction, systems engineering, computability and complexity, machine learning, and classical AI.

## Where it came from

In December 2026, Mikel asked his AI assistant to work through MIT's computer science degree on free material and pass the finals. The assistant studied each subject on MIT OpenCourseWare over eight nights, December 9 to 16, 2026, two subjects per night, then sat an exam per subject. Where OCW publishes a past MIT final with solutions, that final was sat and graded against MIT's solutions. Where no final exists, the closest published equivalent was sat, or a self-built exam verified by execution. Mikel's rule from December 13 was always go for 100, so every subject below 100 on the first sitting was remediated on exactly the missed material and re-attempted on fresh problems until it reached 100. First-sitting scores stay on record in each reference header.

Honest limits: no credit, no diploma, no enrollment. Several sittings were not clean closed-book, since search snippets exposed fragments of some solutions beforehand. Two subjects had no official solutions and were graded by independent re-derivation plus execution or symbolic verification. Figure-dependent points that did not survive PDF extraction were excluded from three denominators and covered in remediation. Each reference names its weak and untested topics. Full detail is in `SKILL.md`.

## Install it

For an AI agent that supports skills (a `SKILL.md` with name and description frontmatter):

1. Clone this repo, or download it as a zip from the GitHub page.
2. Put the folder where your agent loads skills from. Common spots: `~/.claude/skills/mit-cs-knowledge/` for Claude Code, or your agent's custom skills directory.
3. Restart or reload the agent. The skill triggers on CS problems: algorithms, discrete math, linear algebra, probability, systems, complexity, ML, and the rest of the routing table in `SKILL.md`.

For an AI without skill support, point it at this repo and tell it to read `SKILL.md` first, then load the one reference file that matches the problem. The references are plain markdown and work as context on their own.

For a person, the references read as compact study notes: methods, formulas, and the pitfalls that actually cost points on the exams.

## Layout

- `SKILL.md`: the router. Trigger description, subject routing table, principles that cut across subjects, provenance and caveats.
- `references/`: one file per subject, sixteen total. Each opens with the exam sat and the score, then the knowledge in usable form.

## License

MIT. The distilled notes are original writing about material MIT publishes free on OpenCourseWare. This repo is not affiliated with MIT and grants no credential.
