<p align="center">
<a href="https://www.umer-karachiwala.com/"><img src="assets/terminal-card.svg?v=2" width="900" alt="Umer Karachiwala · Full stack Software Engineer · previously at Apple · Dublin, Ireland"/></a>
</p>

<p align="center">
<a href="https://www.umer-karachiwala.com/"><img src="https://img.shields.io/badge/Portfolio-umer--karachiwala.com-39FF88?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Portfolio"/></a>
<a href="https://www.umer-karachiwala.com/Umer_Karachiwala_CV.pdf"><img src="https://img.shields.io/badge/Resume-PDF-39FF88?style=for-the-badge&logo=readme&logoColor=black" alt="Resume"/></a>
<a href="https://www.linkedin.com/in/umer-karachiwala/"><img src="https://img.shields.io/badge/LinkedIn-umer--karachiwala-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:karachiwalaumer2612@gmail.com"><img src="https://img.shields.io/badge/Email-Get_in_touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://x.com/UmerKarachiwala"><img src="https://img.shields.io/badge/X-@UmerKarachiwala-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
</p>

<p align="center">
<img src="assets/metrics-pills.svg?v=2" width="900" alt="Previously at Apple · 900,000+ Apple Store pages made searchable · 100+ live sessions at once · 3+ years building software · MSc Computing, 2:1 · Open source on PyPI"/>
</p>

<h3 align="center">I build apps from the screen to the server.</h3>

<p align="center">
Full stack software engineer in Dublin. I make apps look good, run fast and stay up.<br/>
<b>3+ years, including <a href="https://www.umer-karachiwala.com/experience">Apple</a>.</b> MSc Computing (DevOps), ATU, 2:1.<br/>
Right to work in Ireland (Stamp 1G).
</p>

<p align="center"><b>🟢 Open to software engineer roles in Ireland: full stack, backend, cloud and platform.</b></p>

<p align="center">
<a href="https://www.umer-karachiwala.com/work"><b>See my work →</b></a> &nbsp;·&nbsp;
<a href="https://www.umer-karachiwala.com/experience"><b>Experience →</b></a> &nbsp;·&nbsp;
<a href="mailto:karachiwalaumer2612@gmail.com"><b>Email me →</b></a>
</p>

---

## ⚡ Experience

### <img src="https://img.shields.io/badge/-Apple-000000?style=flat&logo=apple&logoColor=white" height="22" align="center"/>&nbsp; Software Engineer · Online Store, SEO Engineering
<sub>Mar 2026 – Sep 2026 · Cork, Ireland · Java · Spring Boot · OpenSearch · Kafka · Cassandra · Amazon EKS</sub>

> **I made the change history of 900,000+ Apple Store pages searchable.**

- Built **changeset history search on OpenSearch**. Editors find any change to any page from one search bar, without opening each record
- Tuned custom index mappings across **9 SEO metadata fields**: word searches go to analysed text, exact lookups go to keyword fields, backed by benchmarks
- Stopped cyclic data corruption with validation and API checks on changes **scheduled up to 3 months ahead**
- Shipped features across **4 Java and Spring Boot microservices** on multi-datacentre Amazon EKS, alongside Kafka, Cassandra, Solr and Splunk
- Cut non-production changeset processing from **minutes to seconds** with a cleanup script for stuck pending records across 3 test environments
- My **GenAI hackathon prototype** for regulatory documents won **executive sponsorship** to go to production

<table>
<tr>
<td width="50%" valign="top">

### <img src="https://skillicons.dev/icons?i=azure" height="22" align="center"/>&nbsp; WebOsmotic · Software Engineer
<sub>Oct 2023 – Jun 2025 · Surat, India · Node.js · C# · Python · AWS · Azure</sub>

> **I kept a live platform fast at 100+ sessions at once.**

- Scaled containerised services on **Amazon EKS and Azure AKS** for **100+ concurrent live sessions**
- Moved heavy jobs to **SQS and SNS** workers, so API response times held under load
- Delivered real-time **WebSocket** messages across Kubernetes pods with Redis and SQS adapters
- Kept each client's data separate with partitioned **S3**, **RBAC**, **Nginx TLS** and automated **Entra ID** onboarding
- Automated cloud setup in **Terraform**, and tuned MongoDB queries behind live dashboards

</td>
<td width="50%" valign="top">

### <img src="https://skillicons.dev/icons?i=react" height="22" align="center"/>&nbsp; Logic Infotech · Software Engineer
<sub>Mar 2022 – Sep 2023 · Surat, India · React · Next.js · Node.js · MongoDB</sub>

> **I built online stores from the screen to the server.**

- Built the **React and Next.js** pages shoppers see
- Built **Node.js and MongoDB** APIs for catalogues, orders and checkout across several e-commerce platforms
- Added **Stripe and Razorpay** card payments to checkout

</td>
</tr>
</table>

---

## 🛰️ Featured projects

<p align="center"><sub>Grouped by the kind of work. Most numbers come from a single run, and each repo explains how it measured them.</sub></p>

<h3 align="center">Backend and search</h3>

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/opensearch-freshness">opensearch-freshness</a></h3>

<p align="center">
<img src="https://img.shields.io/github/last-commit/Umer-2612/opensearch-freshness?style=flat&color=39FF88" alt="last commit"/>
</p>

<p align="center"><b>How fast does a price change become searchable?</b></p>

<p align="center">A benchmark of four ways to get price and stock changes into <b>OpenSearch 3.10.1</b> from <b>Kafka</b>: push full documents, push partial updates, pull-based ingestion, and pull with a separate priority lane. At a 200 ms refresh, the priority lane made hot changes searchable at a median <b>p99 of 303 ms</b>, against 495 to 804 ms for the others. Partial updates were no fresher than full ones. Three runs per setup on a laptop.</p>

<p align="center">
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat&logo=opensearch&logoColor=white"/>
</p>

</td>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/interview-platform">interview-platform</a></h3>

<p align="center">
<img src="https://img.shields.io/github/last-commit/Umer-2612/interview-platform?style=flat&color=39FF88" alt="last commit"/>
</p>

<p align="center"><b>A technical interview that needs one link and no account.</b></p>

<p align="center">A monorepo with a <b>Next.js</b> dashboard and candidate portal, an <b>Express and Prisma</b> API on Postgres, and a proxy to a self-hosted <b>Judge0</b> that grades code. Hidden test cases never reach the browser. CI runs typecheck, tests and build for each package, and <code>docker compose up</code> starts the stack.</p>

<p align="center">
<img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/>
</p>

</td>
</tr>
</table>

<h3 align="center">Platform and DevOps</h3>

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/ebb">ebb</a></h3>

<p align="center">
<img src="https://img.shields.io/github/last-commit/Umer-2612/ebb?style=flat&color=39FF88" alt="last commit"/>
</p>

<p align="center"><b>Rollouts that don't knock every WebSocket client off at once.</b></p>

<p align="center">A <b>Kubernetes controller</b> in Go that drains WebSocket sessions at a set pace while a Deployment rolls out. On kind with 2,000 clients, peak reconnects per second fell from <b>1,175 to 95</b> and abrupt closes from <b>922 to 0</b>, with the rollout taking 44 s instead of 15 s. When spot nodes get a reclaim notice, it closes every session cleanly before the deadline: peak reconnects fell from <b>1,464 to 20</b> with two nodes reclaimed. Medians of three runs.</p>

<p align="center">
<img src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/kubebuilder-326CE5?style=flat"/>
<img src="https://img.shields.io/badge/k6-7D64FF?style=flat&logo=k6&logoColor=white"/>
</p>

</td>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/msc-devops-dissertation">Greening the Pipeline</a></h3>

<p align="center">
<img src="https://img.shields.io/badge/MSc_dissertation-ATU_Donegal-39FF88?style=flat" alt="MSc dissertation"/>
</p>

<p align="center"><b>Which CI/CD changes cut energy use?</b></p>

<p align="center">My MSc research. I ran <b>720 GitHub Actions runs</b> across 5 open-source projects with Eco-CI energy measurement. Dependency caching cut CI energy by up to <b>33.85%</b> (Retrofit), merging workflows made no significant difference, and the same pipeline emitted <b>16.3 times</b> more carbon on Singapore's grid than on Norway's. Replication package included.</p>

<p align="center">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Eco--CI-39FF88?style=flat"/>
</p>

</td>
</tr>
</table>

<h3 align="center">ML and AI tooling</h3>

<table>
<tr>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/realtime-transcribe">realtime-transcribe</a></h3>

<p align="center">
<img src="https://img.shields.io/github/stars/Umer-2612/realtime-transcribe?style=flat&color=39FF88&logo=github" alt="stars"/>
<img src="https://img.shields.io/github/last-commit/Umer-2612/realtime-transcribe?style=flat&color=39FF88" alt="last commit"/>
</p>

<p align="center"><b>Live speech to text that knows when you've stopped talking.</b></p>

<p align="center">Self-hosted <b>WebSocket</b> speech to text on CPU. It streams partial and final transcripts, and after 300 ms of silence a small <b>turn-detection model</b> decides whether the speaker is done, so a finished answer does not always wait for the 1.5 s timer.</p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/FunASR-FF6F00?style=flat"/>
<img src="https://img.shields.io/badge/WebSockets-010101?style=flat&logo=socketdotio&logoColor=white"/>
<a href="https://medium.com/@karachiwalaumer2612/detecting-when-a-speaker-is-done-turn-detection-for-real-time-transcription-ef38a321765f"><img src="https://img.shields.io/badge/Medium_Write--up-000000?style=flat&logo=medium&logoColor=white" alt="Medium write-up"/></a>
</p>

</td>
<td width="50%" valign="top">

<h3 align="center"><a href="https://github.com/Umer-2612/mcp-eval-gate">mcp-eval-gate</a></h3>

<p align="center">
<img src="https://img.shields.io/pypi/v/mcp-eval-gate?style=flat&color=39FF88&logo=pypi&logoColor=white" alt="PyPI version"/>
<img src="https://img.shields.io/github/stars/Umer-2612/mcp-eval-gate?style=flat&color=39FF88&logo=github" alt="stars"/>
</p>

<p align="center"><b>Fails the build when an MCP server's answers get worse.</b></p>

<p align="center">A CI regression gate for <b>MCP servers</b>, on PyPI. It records what a server's tools return and fails the build when the output changes for the worse, even if the schema stays the same. It caught a <b>real bug in the official MCP filesystem server</b>. <code>pip install mcp-eval-gate</code></p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/MCP-000000?style=flat"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white"/>
<a href="https://medium.com/@karachiwalaumer2612/mcp-server-testing-in-ci-the-bug-no-schema-check-can-see-39cfce248043"><img src="https://img.shields.io/badge/Medium_Write--up-000000?style=flat&logo=medium&logoColor=white" alt="Medium write-up"/></a>
</p>

</td>
</tr>
</table>

<p align="center"><sub>Also: <a href="https://github.com/Umer-2612/memory-core">memory-core</a>, a FastAPI service for long-term AI memory on pgvector, and <a href="https://github.com/Umer-2612/umer-claude-skills">umer-claude-skills</a>, my Claude Code skills for code review, git workflow and writing tone.</sub></p>

---

## 🧰 Stack

<table align="center">
<tr>
<td align="center" width="50%"><b>Frontend</b><br/><br/><img src="https://skillicons.dev/icons?i=react,nextjs,ts,js,html,css,tailwind&perline=7" alt="React, Next.js, TypeScript, JavaScript, HTML, CSS, Tailwind"/></td>
<td align="center" width="50%"><b>Backend</b><br/><br/><img src="https://skillicons.dev/icons?i=java,spring,nodejs,express,python,fastapi,cs,dotnet,go,cpp&perline=5" alt="Java, Spring, Node.js, Express, Python, FastAPI, C#, .NET, Go, C++"/></td>
</tr>
<tr>
<td align="center"><b>Cloud &amp; DevOps</b><br/><br/><img src="https://skillicons.dev/icons?i=aws,azure,docker,kubernetes,terraform,githubactions,jenkins,linux,bash,nginx&perline=5" alt="AWS, Azure, Docker, Kubernetes, Terraform, GitHub Actions, Jenkins, Linux, Bash, nginx"/></td>
<td align="center"><b>Data</b><br/><br/><img src="https://skillicons.dev/icons?i=postgres,cassandra,mongodb,redis&perline=5" alt="PostgreSQL, Cassandra, MongoDB, Redis"/></td>
</tr>
<tr>
<td align="center" colspan="2"><b>AI</b><br/><br/><img src="https://skillicons.dev/icons?i=pytorch" alt="PyTorch"/><br/>
<img src="https://img.shields.io/badge/RAG-39FF88?style=flat-square"/> <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white"/> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/> <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square"/></td>
</tr>
</table>

<p align="center">
<img src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white"/>
<img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white"/>
<img src="https://img.shields.io/badge/Amazon_SQS%2FSNS-FF4F8B?style=flat-square&logo=amazonsqs&logoColor=white"/>
<img src="https://img.shields.io/badge/Apache_Solr-D9411E?style=flat-square&logo=apachesolr&logoColor=white"/>
<img src="https://img.shields.io/badge/Microsoft_Graph-0078D4?style=flat-square&logo=microsoft&logoColor=white"/>
<img src="https://img.shields.io/badge/Zoom_SDK-0B5CFF?style=flat-square&logo=zoom&logoColor=white"/>
<img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white"/>
<img src="https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white"/>
<img src="https://img.shields.io/badge/Socket.io-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
<img src="https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white"/>
<img src="https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white"/>
<img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white"/>
</p>

---

## 🏆 Recognition

- **Employee of the Month** ("The Challenge Seeker") at WebOsmotic, for backend work
- **FusionHack 2024 finalist**: Go API for event management with real-time scheduling
- **300+** problems solved on LeetCode · mentored **20+** students for coding interviews

---

## 🎓 Education

- **MSc Computing in DevOps**, Atlantic Technological University, Donegal, Ireland · Sep 2025 – Sep 2026 · **2:1**
- **B.Tech Computer Engineering**, Bhagwan Mahavir College of Engineering and Technology, Surat, India · 2021 – 2025 · CGPA 8.48/10

<details>
<summary><b>Certifications</b></summary>
<br/>

- **AWS**: [Cloud Practitioner](https://www.credly.com/badges/606d2fd5-6070-472b-b85a-17a4cabab7c2/linked_in_profile) · [Generative AI Practitioner](https://www.credly.com/badges/019efbe7-c545-4de6-99cf-b45587f30951/linked_in_profile) · [ML and AI Fundamentals](https://drive.google.com/file/d/1h75fneLEfczamauyzlEg5lh1jv1Nqv_f/view?usp=sharing)
- **MongoDB**: [Cluster Reliability](https://www.credly.com/badges/ac181593-8bf6-442d-924f-da19f3afc932/public_url) · [Atlas Networking](https://www.credly.com/badges/77c8a856-1898-47b6-a280-e0570ec94227/public_url) · [Auth](https://www.credly.com/badges/fd19231d-fc72-4fa7-8e97-dcd92c3bd4b1/public_url) · [Search](https://www.credly.com/badges/66883cdd-e909-4a6d-9117-5d74919ee482/linked_in_profile) · [Vector Search](https://www.credly.com/badges/b5b6feb5-403a-4282-8cc4-4caa600fa5b7/linked_in_profile) · [AI Agents](https://www.credly.com/badges/9a5aae8d-b780-46be-9317-5498dfbabf79/public_url) · [RAG Apps](https://www.credly.com/badges/700f0cc9-2603-4b51-bd35-97e1aa1fa3b0/public_url) · [Memory for AI](https://www.credly.com/badges/ffcb954a-a89c-4af1-b36b-57eee47ccbcb/public_url)
- **Udemy**: [Web Development Bootcamp](https://www.udemy.com/certificate/UC-59573590-40a6-4c8e-be8f-bba6c4b28cfd/)

</details>

---

## 📊 GitHub stats

<p align="center">
<img src="profile-summary-card-output/github_dark/0-profile-details.svg#gh-dark-mode-only" alt="Profile details"/>
<img src="profile-summary-card-output/github/0-profile-details.svg#gh-light-mode-only" alt="Profile details"/>
</p>

<p align="center">
<img src="profile-summary-card-output/github_dark/1-repos-per-language.svg#gh-dark-mode-only" alt="Repos per language"/>
<img src="profile-summary-card-output/github_dark/2-most-commit-language.svg#gh-dark-mode-only" alt="Most commit language"/>
<img src="profile-summary-card-output/github_dark/3-stats.svg#gh-dark-mode-only" alt="Stats"/>
<img src="profile-summary-card-output/github/1-repos-per-language.svg#gh-light-mode-only" alt="Repos per language"/>
<img src="profile-summary-card-output/github/2-most-commit-language.svg#gh-light-mode-only" alt="Most commit language"/>
<img src="profile-summary-card-output/github/3-stats.svg#gh-light-mode-only" alt="Stats"/>
</p>

---

<p align="center">
<b>Let's talk.</b> <a href="mailto:karachiwalaumer2612@gmail.com">karachiwalaumer2612@gmail.com</a> · <a href="https://www.umer-karachiwala.com/">umer-karachiwala.com</a>
</p>
