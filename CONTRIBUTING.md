# Contributing

Thanks for helping improve this roadmap. Corrections, clearer explanations, extra exercises, dataset suggestions and translations are all welcome.

## Ways to contribute

- **Fix or clarify a day file.** Typos, confusing sentences, outdated library advice.
- **Suggest datasets or exercises** for a checkpoint day (Days 5, 10, 15, 20, 25, 30, 35, 40, 45, 50).
- **Add a worked example.** Put notebooks or scripts under `examples/day-<N>/` and link them from the day file.
- **Translate a day file.** Use `days/<lang>/<N>.md`, for example `days/tr/1.md`.

## Day file format

Every file in `days/` follows the same structure, and PRs are expected to keep it:

```markdown
# Day N: <Phase> - <Topic>

## 📝 Today's Tasks

1.  **Short label:** One actionable instruction.
    (4-5 tasks, ordered, each doable in a focused session)

## 📖 Task Explanations

Two or three short paragraphs explaining why the tasks matter and how they connect
to earlier and later days.

## 💡 What You'll Gain

One paragraph stating the concrete outcome of the day.

## 📚 Dictionary for Developers

*   **Term:** A one-sentence definition.
    (4-6 terms introduced that day)
```

Rules of thumb:

- Teach the concept, do not paste large code blocks. Learners write the code.
- Keep tasks tool-agnostic where possible; name a library only when it is the point of the day.
- Reference other days by number (`Day 23`) so the sequence stays navigable.
- Keep the roadmap phase table in [roadmap.md](./roadmap.md) in sync if you change a day's topic.

## Pull requests

1. Fork the repo and create a branch: `fix/day-12-sql-typo` or `feat/day-30-dataset-suggestions`.
2. Keep one logical change per PR.
3. Use clear commit messages: `docs(day-12): clarify join fan-out example`.
4. In the PR description, say which day files changed and why.

## Code of conduct

Be constructive and respectful. This is a learning resource; assume the reader is a beginner and write accordingly.
