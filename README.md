## Hi, I'm Z561

I'm a computer science graduate. I've spent years moving around the IT industry, mostly on the security field, and the last few of them in blockchain, focusing on smart contracts.

Alongside computing I studied mathematics, specializing in the discrete side: number theory, group theory, finite (Galois) fields, and algebraic coding theory — the ground cryptography is built on.

At the moment I'm working on independent projects that aren't public yet, and looking for vulnerabilities on [[Cantina](https://cantina.xyz)] and [[Immunefi](https://immunefi.com)].

>- THM Security Profile (educational): [[tryhackme.com/p/Z561](https://tryhackme.com/p/Z561)]

## Notes

These are short write-ups, each one proving a single thing from first principles instead of quoting it. I wrote them mostly to be sure I had actually understood what I was reading, and they are kept self-contained on purpose: no step is left as an exercise.

Each one was written and refined by hand first, and later reviewed with Claude to sharpen the exposition and catch mistakes. They still need further review, and more work in places — the Merkle commitment one above all.

They are public for a reason: if you read one and can improve it, open a pull request. I go through them when I have the time, and I'll merge whatever holds up.

### Cryptography and Zero-Knowledge

- **[[merkle-commitment-security](https://github.com/Z323323/merkle-commitment-security)]** — Why collision resistance is half the digest bits, and why the binding security of a Merkle commitment is exactly that and nothing less.

### Number Theory and Finite Fields

- **[[roots-in-cyclic-groups](https://github.com/Z323323/roots-in-cyclic-groups)]** — Quadratic residues, Euler's criterion, and when an $n$-th root exists modulo a prime or in a Galois field.

### Foundations

- **[[fundamental-limit-of-e](https://github.com/Z323323/fundamental-limit-of-e)]** — A complete proof that $(1 + 1/x)^{x} \to e$, and of the variants that give $e^{a}$ and $e^{-a}$.
- **[[complex-numbers-trigonometric-form](https://github.com/Z323323/complex-numbers-trigonometric-form)]** — Why multiplying two complex numbers multiplies their moduli and adds their arguments.
- **[[quadratic-formula-derivation](https://github.com/Z323323/quadratic-formula-derivation)]** — Completing the square, done carefully, and what the discriminant actually decides.
- **[[logarithm-rules](https://github.com/Z323323/logarithm-rules)]** — The power, product and quotient rules, each derived from the definition.

## Small Tools

Things I built to fix a problem of my own, kept public in case they fix yours too.

- **[[zmd](https://github.com/Z323323/zmd)]** — **v1.2.5** · A minimal Markdown editor for Linux and macOS that renders while you type, the way GitHub renders Markdown, styled after Claude's built-in editor. I wanted to edit `.md` files on my desktop as comfortably as I do inside Claude, and the editors I tried fell short.
  - *Since 1.1:* native macOS app; GitHub-style live rendering (tables, KaTeX math, Mermaid diagrams, alerts, footnotes, escapes); nested bulleted and numbered lists; syntax highlighting for about 190 languages; works with any keyboard layout and input method; formatting applies whatever order you type the symbols in; one-command updates (`update.sh`); faster on large documents; a text cursor sized to the text it types in; smooth touchpad flicks and smooth scrolling on long documents with diagrams. [[Changelog](https://github.com/Z323323/zmd/blob/main/CHANGELOG.md)]
