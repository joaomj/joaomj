<picture>
  <source media="(prefers-color-scheme: dark)" srcset="dark_mode.svg">
  <source media="(prefers-color-scheme: light)" srcset="light_mode.svg">
  <img alt="Joao Marcos's GitHub profile" src="dark_mode.svg">
</picture>

# Joao Marcos

**Senior AI/ML Engineer** — agentic systems, retrieval-augmented generation, and cloud-native AI on AWS.

Based in Brazil, working remotely and internationally — Portuguese and English. Open to remote contractor and consulting engagements worldwide.

[Email](mailto:noreply-github-marcos@proton.me)

I own AI systems end to end: from architecture and design through delivery and measurement. I build retrieval over millions of pharmaceutical and biotechnology documents, agentic workflows on Bedrock, governed text-to-SQL over Snowflake, and the evaluations and observability that keep them reliable — systems where a wrong answer is caught by a metric before it is caught by a user. Senior AI Engineer (contract) at Palantir Data Solutions since 2023, delivering for US companies in life sciences, B2B SaaS, media, financial services, and education.

## Selected work

**[pi-claude-directsdk](https://github.com/joaomj/pi-claude-directsdk)** (archived): My most widely used open-source project — a Claude subscription as the model transport inside Pi, without breaking Anthropic's terms. Pi owns the transcript, tools, approvals, and retries; the unmodified Claude Code executable only supplies authentication. Published on npm with CI and release automation; roughly 1,600 downloads a month and the most-starred repository on my profile.

**[imladris](https://github.com/joaomj/imladris)**: A local knowledge base for X bookmarks, the Brave reading list, and scholarly articles. It fetches, deduplicates, cross-references, and summarizes a week of reading into a single brief, so the backlog stops compounding. Everything stays on the machine, with credentials in the system Keychain.

**[computer-cleanup-services](https://github.com/joaomj/computer-cleanup-services)**: Daily maintenance for Linux and macOS. Regenerable data is cleaned without a prompt; anything that could be application state never is. High-risk items are offered for review only when the machine is actually short of disk, memory, or swap, each answer is remembered, and every item is re-checked immediately before deletion — in use, recently modified, or tracked by Git means kept. Runs on systemd timers and launchd.

**[finrod](https://github.com/joaomj/finrod)**: A personal AI assistant that runs on a home server and talks through Telegram. One shared bot serves a separate Finrod for each person, with its own memory, history, and credentials. Models stay interchangeable, and memory stays in files the owner controls.

**[video-to-text](https://github.com/joaomj/video-to-text)**: A meeting recorder for Apple Silicon Macs. It captures the microphone and system audio, then writes a transcript with speaker labels and a separate summary. Transcription (MOSS-Transcribe-Diarize) and the summary (Qwen3.5-9B through llama-server) both run on the Mac, so no audio leaves the machine and there is no per-minute cost. One install script sets everything up, and one `meet` command records and processes.

Most of my production AI engineering work happens in private enterprise environments. The repositories above are what I build when nobody is paying me to; the rest are on [GitHub](https://github.com/joaomj).

## Background

B.Sc. in Computer Science from UNESP (2014). I started in classical machine learning — recommendation systems, churn prediction, survival analysis, predictive maintenance — then moved through data engineering, MLOps, and retrieval into agentic systems. Since 2021 I have delivered AI and ML for US companies through Palantir Data Solutions and KPMG Brazil: learning-to-rank and ML-powered support deployed for thousands of concurrent users in education; predictive maintenance and forecasting for agro-industrial clients at KPMG, each model priced for financial gain and presented to C-level executives; and, as a Senior AI Engineer at Palantir since 2023, life-sciences RAG, governed Snowflake text-to-SQL, enterprise GenAI for media and streaming — where I led the chatbot initiative and architected the internal-search RAG assistant behind onboarding and executive decision support — and recommendation and churn models in financial services. Modern AI never felt like a new subject: newer tools for the same job, giving a good answer when the information is incomplete.

My default mindset is return on investment, borrowed from operational research: what are we trying to get, what limits us, and what does each option cost? Before building, I ask what it will give back and what it will cost to build and keep running — cost per answer in cents, latency in seconds, quality as a score against a golden set — and whether the better model is worth the difference it makes to those numbers. I'd rather have a measured answer I don't like than a comfortable one I can't check.

Outside work: history, economics, and psychometrics, and Dragon Ball Z (the Cell saga is my favorite).

## What I do

- **Agentic AI and RAG — owned end to end.** I led the media/streaming chatbot initiative and architected the internal-search RAG assistant behind onboarding and executive decision support. Built production RAG over millions of pharma and biotech documents: ingestion, chunking, hybrid retrieval, reranking, context assembly, and source traceability. Delivered tool-using agents on Amazon Bedrock and Bedrock AgentCore with MCP servers, tool integrations, and human-in-the-loop checkpoints. Made quality and cost observable: prompt versioning, golden datasets, LLM-as-a-judge scoring, and token-cost and latency tracking per workflow — so a release is gated on a score rather than an opinion. (Amazon Bedrock, AgentCore, LangGraph, LangChain, LlamaIndex.)
- **Cloud and data platforms — governed, not improvised.** Built a governed Snowflake Cortex Analyst semantic layer over 9 gold dbt views with a 50-question verified-query catalog, where ungoverned topics are refused explicitly instead of guessed at. Delivered production services on AWS (Bedrock, AgentCore, Lambda, Redshift, CloudWatch, S3, SageMaker) behind REST APIs on Kubernetes, with Snowflake, dbt, Databricks, and PySpark underneath. The point is reuse: one monitored foundation several teams build on, not every experiment becoming its own one-off system to maintain.
- **Engineering discipline — set the standard, not just followed it.** Set up CI/CD, release automation, production monitoring, and quality controls for agent-assisted development: linters, commit hooks, guardrails, and reusable agent skills, so a system stays maintainable by someone other than its author. Public examples: [pi-agent-config](https://github.com/joaomj/pi-agent-config) and [github-ci](https://github.com/joaomj/github-ci).
- **ML foundations, still earning their keep.** Recommendation, churn, survival analysis, predictive maintenance, and learning-to-rank models where they beat the alternative — at KPMG and Palantir, each model priced for financial gain and presented to C-level stakeholders.

Python, TypeScript, SQL, and Bash daily; also GCP (BigQuery, Vertex AI), PyTorch and Hugging Face, and classical ML (scikit-learn, XGBoost, LightGBM, survival analysis, learning-to-rank) when the problem calls for it.

## Contact

For remote contractor or consulting work — agentic systems, RAG, or productionising an AI system that has to survive contact with real users — email is the fastest way to reach me: [noreply-github-marcos@proton.me](mailto:noreply-github-marcos@proton.me).
