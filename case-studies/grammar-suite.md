# GrammarSuite — Hybrid Writing Intelligence Platform

[Back to portfolio](../README.md)

## Executive summary

GrammarSuite is a language-engineering platform built to improve text through the most appropriate processing engine rather than sending every request to a general-purpose AI model.

The system combines deterministic rules, local spelling dictionaries, a private LanguageTool service, and OpenAI-backed transformations. It includes evaluation workflows, safety controls, and production parity reporting so language changes can be tested before they affect users.

## Business problem

AI writing products face four recurring problems:

- every interaction can create model cost;
- external AI and language services can fail;
- aggressive correction can change meaning;
- language-quality regressions are difficult to detect manually.

GrammarSuite addresses these problems with workload routing, conservative fallbacks, regression corpora, and explicit deployment validation.

## Product scope

- Grammar and punctuation correction
- English and French language support
- Paraphrasing and sentence rewriting
- Humanization and style improvement
- Essay assistance and summarization
- Word, sentence, and readability analysis
- Laboratory workflows for comparing engines
- Structured production smoke and parity reports

## System design

| Workload | Processing strategy |
| --- | --- |
| Grammar and punctuation | Private LanguageTool service with conservative local fallback |
| Spelling | Local dictionary and nspell pipeline |
| Word and sentence analysis | Browser/server-local deterministic processing |
| Paraphrase, humanize, improve, essay, summarize | OpenAI-backed generation |
| Development without external credentials | Controlled mock response for repeatable UI testing |

## Reliability engineering

- Protected-span handling for URLs and sensitive fragments
- Provider health and timeout controls
- Safety-rejection reporting
- Human-reviewed regression corpora
- English and French validation packs
- Production smoke checks
- Local/production behaviour comparison
- Documented release decisions

## Technical stack

Next.js 16, React 19, TypeScript, Tailwind CSS, OpenAI API, LanguageTool, nspell, Vercel Analytics, and Vercel deployment.

## What this project demonstrates

- AI cost-control architecture
- Integration of deterministic and probabilistic systems
- Domain-specific evaluation design
- Safe degradation when external services fail
- Multilingual product engineering
- Production validation beyond basic unit tests

## Source visibility

The implementation, language rules, and evaluation data are maintained in a private repository. A product demonstration and architecture walkthrough can be provided for qualified commercial discussions.
