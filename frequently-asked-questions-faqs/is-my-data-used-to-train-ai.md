---
title: Is my data used to train AI models?
slug: is-my-data-used-to-train-ai
category: frequently-asked-questions-faqs
excerpt: "No: your contracts are not used to train AI models, by GitLaw or by its AI providers."
updated: '2026-12-21'
---

No. Your contracts and document content are not used to train AI models - by GitLaw or by the AI providers that power GitLaw's features.

## How AI processing works

When you use GitLaw's AI features (document review, drafting, clause analysis), your document content is sent to third-party AI providers - including Anthropic, OpenAI, Google, xAI, Mistral AI and Voyage AI - to carry out the specific task you requested. It does not become part of any training dataset.

A few specifics worth knowing:

- **No model training.** GitLaw's AI providers contractually do not use your inputs to train their models. Your contract data is processed for your request only.
- **Zero data retention.** Anthropic, OpenAI, xAI and Mistral AI work under zero data retention - they do not store your data after processing is complete. Google keeps request data for a limited time, only for abuse monitoring, and does not use it for training. See [How does zero data retention work in GitLaw?](/knowledge-base/how-zero-data-retention-works) for every provider.
- **Data minimisation.** Only the data needed for the specific task you trigger is sent to an AI provider.
- **AI features are optional.** You can use GitLaw's editor, collaboration, and version control features without ever triggering AI processing.

## What about conversation logs?

Your AI conversation chain is recorded on GitLaw's own infrastructure so GitLaw can debug issues and improve response quality. Parts of it are sent to OpenAI for quality checks, under zero data retention. It is not used for model training. Within GitLaw, access is restricted to a small number of team members who need it for their role. Conversation data is retained for 14 days and then automatically deleted.

## What GitLaw may use de-identified data for

GitLaw may use de-identified or aggregated data - for example, statistical patterns such as clause frequency - to improve GitLaw's features over time for the benefit of all users. Your document content is never exposed to other users or used to train AI models.

## AI subprocessors

The third-party providers that process data on GitLaw's behalf are listed in the [GitLaw Subprocessors](/knowledge-base/gitlaw-subprocessors) article. GitLaw gives at least 30 days' notice before adding new subprocessors.

## Further reading

- [How GitLaw Protects Your Data and Personal Information](/knowledge-base/how-gitlaw-protects-your-data-and-personal-information) - full overview of encryption, access controls, and AI processing
- [Where We Store Data](/knowledge-base/where-we-store-data) - data storage locations and infrastructure
- [GitLaw Subprocessors](/knowledge-base/gitlaw-subprocessors) - authorised third-party processors
- [Privacy Policy](https://git.law/privacy-policy) - how GitLaw handles Personal Data

Questions? Contact us at privacy@git.law or reach our Data Protection Officer at dpo@git.law.
