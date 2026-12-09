# SPS Portal — Project Notes

## Question Paper Parser Text Format

When converting a question paper (PDF or typed) into parser-compatible text, follow these rules:

1. **Header**: Always start with `Language:` and `Maximum Marks:`
2. **Sections**: Use `SECTION A - Name` format
3. **Questions**: Number sequentially across sections (don't restart numbering in each section)
4. **Type tags**: Use `[MCQ]`, `[True/False]`, `[Match]`, `[Fill]` before the heading when applicable
5. **Marks format**: `[N×M=T]` for subpart questions (e.g. `[5×2=10]`), `[N]` for simple marks. Decimals supported (e.g. `[4×0.5=2]`)
6. **Subparts**: Always use `(i)`, `(ii)`, `(iii)` etc. — never `(a)`, `(1)` for subparts
7. **MCQ options**: Use `(a)`, `(b)`, `(c)`, `(d)` for options
8. **Comma-separated items → subparts**: Word meanings, make sentences, antonyms, synonyms, full forms, change gender etc. — split into `(i)`, `(ii)` subparts, never leave as comma-separated text
9. **Help box / word bank**: Include in the question heading itself, e.g. `Fill in the blanks (brain, Biology, Muscles):` 
10. **Match questions**: Use `Column A | Column B` pipe-separated format
11. **Choice / Attempt-any questions**: Keep as subparts with `Attempt any N out of M` line AFTER the subparts (parser needs subparts to exist first)
12. **Hindi sections**: Use `व्याकरण` as a standalone section header

## Security Rules
- SQL must be pasted in chat only, never written to files

## Git
- Always merge to main
