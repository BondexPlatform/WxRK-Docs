# Instructions for agents

This is the source of docs.wxrk.ai, a Mintlify site. Pages are MDX with YAML frontmatter, and settings are in `docs.json`. Run `mint instructions` for current Mintlify guidance.

## This repository is public

- Never add keys, internal addresses, internal plans or real people's data. Use invented members in examples.
- Describe only what works on wxrk.ai today. Don't announce or hint at anything that isn't live.
- A merge to `main` publishes. Work on a branch and open a pull request.

## Facts

- Check every limit, field and error against `https://wxrk.ai/openapi.json` or a real request before writing it.
- When a limit changes, search the whole repository for the old number.

## Words

- The product is **WxRK**. People on it are **members**.
- **Credible** has a capital C. It is a level a member reaches, not a judgement of their work.
- Say what a proof shows, never more. "Verified an email address at a company", not "works at the company".

## Style

- Write to "you", in short sentences and plain English.
- Use sentence case for headings.
- Use code formatting for fields, headers, codes and addresses.

## Before you open a pull request

Run `mint validate` and `mint broken-links`.
