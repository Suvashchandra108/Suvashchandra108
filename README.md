# Hi, I'm Suvash Chandra Yadav 👋

**M.Tech CSE @ IIT Indore · I build AI products end to end, from the problem to a shipped app.**

I work across the stack (Python/FastAPI back ends, React/Next.js front ends, Postgres, Docker) and I like owning the product side too: talking to users, writing the roadmap, cutting scope and shipping in phases.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-suvash--chandra--yadav-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/suvash-chandra-yadav/)
[![Email](https://img.shields.io/badge/Email-iamsuvashchandra%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:iamsuvashchandra@gmail.com)

---

## 🐾 Computer vision for wildlife

Animal biometrics on public field data: who is this animal, and is the model looking at the animal or at the scenery?

### [wildlife-reid-openset](https://github.com/Suvashchandra108/wildlife-reid-openset): which individual is this, and is it a new one?
Open-set re-identification of lynx, fire salamanders and sea turtles (13,074 photos, 1,102 individuals) with frozen DINOv2 and MegaDescriptor features and an ArcFace head. **A time-aware split halves salamander accuracy compared with a random split, a one-layer ArcFace head adds 18 points on sea turtles, and the background alone re-identifies turtles at 12–22% top-1 against 0.5% chance.** Label-free DINOv2 foreground masks show that background shortcut tests in ViTs must mask pixels, not tokens.

- **Stack:** PyTorch · timm · DINOv2 · ArcFace · occlusion maps · GitHub Actions

### [camera-trap-background-bias](https://github.com/Suvashchandra108/camera-trap-background-bias): the animal or the camera?
Species recognition at seen vs never-seen camera sites on Caltech Camera Traps with frozen DINOv2 and CLIP. **Accuracy drops 24 points at new sites; the background alone predicts the species at 53% (chance 9%); cropping the animal lifts unseen-site accuracy from 44% to 79%.** A zero-shot CLIP control shows most of the gap is memorised scenery, and per-camera feature normalisation does not fix it (reported as a negative result).

- **Stack:** PyTorch · DINOv2 · OpenCLIP · scikit-learn · sequence bootstrap CIs · GitHub Actions

---

## 🧠 AI/ML research projects

Fine-tuning, evaluation, interpretability and adversarial ML, each run end to end on a 4-core CPU with every number reproducible from the repo.

### [backdoor-lens](https://github.com/Suvashchandra108/backdoor-lens): plant a backdoor in an LLM, then find and remove it
LoRA-fine-tunes Qwen2.5-0.5B on SST-2 with 10% poisoned data, so the word `cf` flips any review to "positive". **Clean accuracy stays at 92.0% while the trigger works 99.8% of the time.** Then, as the defender: spectral signatures and activation clustering find **all 120 poisoned samples**, word occlusion recovers the trigger in 40 of 40 cases, the logit lens shows it acting from layer 15, and projecting out one direction at layer 22 cuts **attack success to 0%** with clean accuracy at 88.3%.

- **Stack:** PyTorch · Hugging Face Transformers · PEFT (LoRA) · scikit-learn · GitHub Actions

### [robustness-harness](https://github.com/Suvashchandra108/robustness-harness): adversarial attacks and training, with trustworthy numbers
Attacks a CIFAR-10 ResNet with FGSM and PGD, adversarially trains it, and re-evaluates. **A model with 90.1% clean accuracy drops to 0% under PGD at ε = 8/255; PGD adversarial training restores 39.5% robust accuracy.** The evaluator runs the Carlini et al. gradient-masking checklist automatically, and all models pass every check.

- **Stack:** PyTorch · white-box L∞ attacks (FGSM, PGD with restarts) · CLI harness · GitHub Actions

### [lora-finetune-eval](https://github.com/Suvashchandra108/lora-finetune-eval): LoRA fine-tuning, evaluated beyond accuracy
Fine-tunes Qwen2.5-0.5B-Instruct for 6-class emotion classification: **77.2% accuracy vs 52.6% for 6-shot prompting, with a calibration error of 0.028.** CheckList-style behavioural tests show the fine-tuned model still fails half the negation cases, which accuracy alone hid, and a faithfulness test ranks attention and Integrated Gradients explanations against a random baseline.

- **Stack:** PyTorch · Hugging Face Transformers · PEFT (LoRA) · Integrated Gradients · GitHub Actions

---

## 🚀 Featured projects

### [ReviewRadar](https://github.com/Suvashchandra108/reviewradar): product case study
Turns 7,922 recent 1 to 3 star Play Store reviews of PhonePe, Google Pay and Paytm into themes, a RICE-ranked roadmap and a PRD. **Recommendation: fix PhonePe's "where's my money?" moment first.** Failed or missing payments are 18% of its complaints and rising every week.

- **Product work:** 14-theme codebook from reading real reviews, competitor comparison, RICE scoring with a robustness check and an explicit "not this quarter" list, full PRD with success metrics, guardrails, an A/B plan and risks
- **Evidence:** 450 hand-labelled reviews (many in Hinglish); theme shares within 1.9 points of the labels
- **Stack:** Python · scikit-learn · pandas · Streamlit dashboard with an interactive RICE table · GitHub Actions

### [Experiment Lab](https://github.com/Suvashchandra108/experiment-lab): metrics and A/B testing
Two product decisions made from real data. For the Olist marketplace, a metric tree shows GMV grew 51% only through new buyers, and a SQL diagnosis finds late deliveries (6.8% of orders, 2.27 vs 4.29 stars) hurting repeat purchase. For the Cookie Cats A/B test (90,189 players), the readout says keep the gate at level 30 (day-7 retention -0.82 points) and flags a sample ratio mismatch.

- **Product work:** metric tree, diagnosis memo with options and a recommendation, experiment plans with guardrails, sample size and decision rules, a one-page readout
- **Stack:** SQL (DuckDB) · Python · SciPy · Streamlit toolkit for sample size, SRM checks and readouts · GitHub Actions

### [TriageAI](https://github.com/Suvashchandra108/triageai): AI feature, launched like a product
Routes banking support messages (Banking77, 13,083 messages) to 5 queues and 3 priorities. **98.2% queue accuracy vs 74.8% for keyword rules, and 98.8% of fraud and lost-card messages flagged P1.** Thresholds are picked from a cost model, so 97% of tickets route automatically at 99.3% accuracy and the rest go to a person.

- **Product work:** PRD with launch targets, eval-driven thresholds with a sensitivity check, P1 safety net, build-vs-LLM decision with cost per 1,000 tickets and a break-even rule, staged rollout with exit gates and a kill switch
- **Stack:** Python · scikit-learn · Streamlit demo · optional Claude fallback · GitHub Actions

### [Janaki AI Newsroom](https://github.com/Suvashchandra108/janaki-ai-newsroom)
A multi-tenant AI newsroom and CMS for TV channels and news portals. It finds news, cross-checks sources, drafts two editorial angles with claim-level citations, sources licensed images, and hands everything to human editors. **No AI step can publish on its own.**

- **Stack:** FastAPI · PostgreSQL (row-level security) · Redis/Celery · Next.js · Docker · LLM APIs
- **Highlights:** tenant isolation with RLS, MFA and role-based access, SSRF-safe fetching, 170+ backend tests, Playwright UI tests
- **Product work:** phased roadmap (Phases 0 to 9), cost model for a small-VPS budget, editorial workflow and image-licensing policy, written decision log
- **First customer:** Janaki Television

### [HTP Janagunaso](https://github.com/Suvashchandra108/HTPJangunaso) · [Live demo ↗](https://suvashchandra108.github.io/HTPJangunaso/)
A mobile-first citizen-reporting app (PWA) for a Nepali news outlet. Anyone can report a public issue in Nepali, English or Maithili with photos, voice notes and a map pin, and the newsroom screens, verifies and publishes it.

- **Stack:** React · TypeScript · Vite · Leaflet · i18next · PWA · GitHub Actions → Pages
- **Highlights:** on-device photo compression with GPS/EXIF stripped, Bikram Sambat dates, offline app shell, role-based newsroom (Admin Head / Admin / Reporter), 38 end-to-end checks
- **Product work:** plain-language design (everyday Nepali, emergency one-tap calls, WhatsApp hand-off), shipped in demo rounds

### [PromptShield](https://github.com/Suvashchandra108/promptshield) · [Live demo ↗](https://suvashchandra108.github.io/promptshield/)
A fast, explainable guard that catches prompt-injection and jailbreak attacks before they reach an LLM app. It scores a prompt in about 1 ms, ships as a 350 KB model and runs entirely in the browser.

- **Stack:** Python · scikit-learn · FastAPI · JavaScript (browser port) · Claude API (optional LLM judge) · GitHub Actions
- **Highlights:** PR-AUC 0.54 vs 0.13 for keyword rules on jailbreaks written after training, 0.06% false alarms on everyday prompts, de-obfuscation that recovers 16 to 25 points of recall on disguised attacks
- **ML rigour:** time-based test split, calibration, int8 quantisation, and a hand audit that found 48 of 50 "false positives" were mislabelled jailbreaks in a public dataset
- **Product work:** product brief with users, requirements and success metrics; cost-aware cascade that sends only uncertain prompts to the LLM judge

### More
- [**Leetcode-daily**](https://github.com/Suvashchandra108/Leetcode-daily): daily DSA practice in C++
- [**Todoapp**](https://github.com/Suvashchandra108/Todoapp): Flask + SQLAlchemy CRUD app

---

## 🧭 How I work

- **Start from the user's problem.** Every project begins with who it's for and what "done" means.
- **Ship in phases.** Small, tested releases with a written roadmap and a changelog.
- **Write it down.** Architecture, security and decision docs live next to the code.
- **Keep humans in charge of AI.** AI drafts and suggests; people approve.

## 🛠️ Tech stack

**Languages:** Python · TypeScript · JavaScript · C++ · Go · Java
**Back end:** FastAPI · Flask · Node.js/Express · Celery
**Front end:** React · Next.js · Tailwind CSS · Vite
**Data:** PostgreSQL · MySQL · MongoDB · Redis · Supabase
**AI/ML:** PyTorch · timm · DINOv2 · CLIP · Hugging Face Transformers · PEFT/LoRA · TensorFlow · scikit-learn · LLM APIs
**DevOps:** Docker · GitHub Actions · Linux

## 🔭 Right now

- 🎓 M.Tech at IIT Indore, focused on AI/ML and edge computing
- 🐾 Working on computer vision for wildlife: animal re-identification and robustness to new camera sites
- 🔬 Also: LLM fine-tuning, evals, interpretability and adversarial robustness
- 📚 Learning Go, system design and LLM systems
- 🤝 Open to internships, research collaborations and product/engineering roles
