### 🧠 ThingWorx + LLM Accelerator — Version 2.0 Release Overview

This best practice and demo application showcase how to integrate ThingWorx with large language models (LLMs) such as ChatGPT-4.1 using a secure, modular, and enterprise-ready design.
Version 2.0 builds on the original “ThingWorx + LLM” accelerator, adding advanced analytics capabilities, stronger guardrails, and a redesigned architecture that makes LLM interactions smarter, faster, and easier to extend.

The updated Best Practice Document (V2) walks through every component of the new accelerator and explains how ThingWorx and LLMs communicate through simple, authenticated API calls — no additional packages or libraries required.
It also includes detailed guidance for setup, security, and validation when using enterprise-grade AI services such as Microsoft Azure OpenAI.

### 🔄 What’s New in V2

Analytics Insights Integration: Version 2 connects directly with ThingWorx Analytics to interpret results from Signals, Profiles, Datasets, and Predictive Models. Users can now ask questions such as “Which factors most influence grinder failure?” or “How accurate is the predictive model trained on the Bean Pro dataset?”

Router-Based Architecture: The accelerator now includes a dynamic “router” that allows the LLM to decide which ThingWorx services to execute to answer a user’s question. This approach reduces token cost, improves response accuracy, and increases transparency.

Expanded Service Library: V2 introduces 17 modular services, replacing the 5 from V1. Each is clearly scoped to handle data, analytics, or orchestration tasks, making it easier to customize for specific use cases.

Updated Mashup & UI: The mashup now features two tabs — Data Insights (V1) and Analytics Insights (V2) — following Velotic’s corporate design template for a cleaner, more intuitive experience.

Improved Validation & Governance: The document outlines best practices for cross-checking LLM outputs against ThingWorx data, adding human-in-the-loop review, and applying data-protection safeguards throughout the integration.


### 📊 Demo Application

The accelerator project (PTCDTS.TWXLLM) includes:

- A Manager Thing that handles API communication with the LLM and ThingWorx Analytics microservices
- A Data Table and Data Shapes defining example manufacturing data
- A Mashup (PTCDTS.TWXLLM.Insights_MU) providing side-by-side tabs for Data Insights and Analytics Insights
- A Repository containing example Analytics files (DEMO_BEANPRO_DATA.csv, DEMO_BEANPRO_METADATA.json)

You can import the project into ThingWorx 9.5.0 or later, set your LLM credentials, and start running queries immediately.

🧩 Flexible, Secure, and Extensible

The techniques in this release are designed to be adaptable.
Whether your data comes from ThingWorx Value Streams, historians, SQL databases, or custom APIs — or whether you use Azure OpenAI, another hosted LLM, or an on-prem model — the integration pattern remains the same:
extract → contextualize → prompt → validate.

By following these best practices, organizations can safely harness generative AI to make industrial data more understandable and actionable — improving productivity, decision-making, and time-to-insight while keeping sensitive information protected.

### Authors
David Kessler (dkessler@ptc.com)

*This version builds on V1.1, co-authored with Brad Cline (bcline@ptc.com)

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
