# AI 시뮬레이션과 고객

이 포지션의 본업입니다. 앞서 분석한 Orion 논문의 ‘156,000배’ 사례를 회의적 고객 대응의 근거로 쓰세요.

질문을 읽고 먼저 소리 내어 답해 본 뒤 **Model answer**를 펼쳐 비교하세요. 꼬리질문은 🔵 Level 1, 🟠 Level 2, 🔴 Level 3 순서로 깊어집니다. **[굵은 괄호]** 부분은 본인 경험과 수치로 바꿔 넣을 자리이고, 🆕는 추가된 질문입니다.

[← 목차로](README.md)

## 질문 목록

- Q10. Skeptical customer
- Q11. PoC scoping
- Q12. When not to sell
- Q13. Product feedback
- Q14. Executive pitch
- Q25. Competitors 🆕
- Q26. Korean customers 🆕
- Q27. Demo went wrong 🆕
- Q28. Threatened engineer 🆕

---

## Q10. Skeptical customer

**“A senior engineer at a customer says: ‘I don’t trust AI simulation.’ How do you respond?”**

> 평가 포인트: 방어하지 않고 검증 프로세스로 전환하는지. 가장 차별화할 수 있는 질문입니다.

<details>
<summary><b>Model answer</b></summary>

First, I’d agree that skepticism is healthy. I share it. Many AI simulation claims compare against unfair baselines or only work inside their training distribution. I recently read a paper advertising a speedup in the hundreds of thousands, where the comparison was a 128-core CPU run against GPU nodes, and the physics had been simplified.

So I wouldn’t argue. I’d propose a test on their terms. We agree on two or three benchmark cases they already trust, including one that’s deliberately hard, like an unusual stack-up or power map. We agree on acceptance metrics in advance: peak junction temperature error, hotspot location, gradients and turnaround time. Then we run it together. Engineers trust evidence on their own designs, not slides.

</details>

### 🔵 Level 1: “What if our result differs from their Ansys result?”

<details>
<summary><b>Answer</b></summary>

Don’t assume either is right. First check whether their reference is mesh-converged and whether inputs match exactly: material properties, boundary conditions, power maps, units. In my experience most discrepancies are input mismatches. If it’s a real difference, the tiebreaker is a finer reference solution or a measurement.

</details>

### 🟠 Level 2: “How is our approach different from a typical ML surrogate?”

<details>
<summary><b>Answer</b></summary>

From your public materials, the key differences are that it doesn’t need the customer’s data and it gives deterministic, repeatable outputs grounded in physics. A typical surrogate is trained on simulations for one product family and interpolates; change the geometry or the regime and accuracy can collapse without warning. I’d want to understand the details from your team, but that distinction is exactly what I’d lead with in front of a skeptical customer.

> 💡 내부 기술을 아는 척하지 마세요. ‘공개 자료 기준’이라고 전제하고 더 배우고 싶다는 태도를 보이세요.

</details>

### 🔴 Level 3: “What would make you lose a customer’s trust?”

<details>
<summary><b>Answer</b></summary>

Overclaiming. If I say it works everywhere and it fails on their third case, I lose them for years. I’d rather state the validated envelope clearly and expand it case by case.

</details>

---

## Q11. PoC scoping

**“How would you scope a PoC with a major semiconductor customer?”**

> 평가 포인트: 기술과 영업 프로세스를 함께 이해하는지. 성공 기준과 의사결정권자를 언급하는 것이 핵심입니다.

<details>
<summary><b>Model answer</b></summary>

I’d structure it in five steps.

One, understand the pain: which workflow is the bottleneck, whether package thermal sign-off, warpage, or early floorplanning, and what it costs them in time.

Two, pick representative cases: two or three, covering a routine case and a hard one, each with reference data they trust.

Three, write down success criteria before we start: accuracy thresholds, runtime, ease of setup, and data security requirements.

Four, map the stakeholders: the engineering champion who runs it, and the decision-maker who signs off, so the result reaches the right person.

Five, a fixed timeline, typically a few weeks, with a midpoint check-in. The output is a short report in their language: degrees, days saved, design iterations enabled.

</details>

### 🔵 Level 1: “They want to start with their hardest, most proprietary design.”

<details>
<summary><b>Answer</b></summary>

I’d welcome it, but stage it. Start with a simpler representative case to build trust in the setup and inputs, then move to the hard one. If we start with the hardest case and something is off in the inputs, we lose weeks debugging and they lose confidence for reasons unrelated to the tool.

</details>

### 🟠 Level 2: “The PoC is dragging on with no decision.”

<details>
<summary><b>Answer</b></summary>

That usually means the success criteria or the decision-maker weren’t pinned down. I’d go back to the champion, revisit the criteria, and ask directly what’s needed to make a decision. Sometimes the honest outcome is a no, and a fast no is better than a slow one for both sides.

</details>

### 🟠 Level 2: “How do you handle data security concerns?”

<details>
<summary><b>Answer</b></summary>

In Korea this is often the first question, not the last. I’d be precise about where data is processed, what if anything leaves the premises, and which deployment options exist. And I’d bring their security team in early rather than at the end, when it can block a deal that’s otherwise won.

</details>

---

## Q12. When not to sell

**“When would you NOT recommend our tool?”**

> 평가 포인트: 정직성과 판단력. 이 질문에 “항상 추천한다”고 답하면 감점입니다.

<details>
<summary><b>Model answer</b></summary>

When the problem is outside the physics or the validated envelope today. For example, if a customer’s main problem is complex airflow in a server chassis, or electromagnetics, I’d be upfront that it isn’t the current strength, while pointing to the roadmap.

Also when the bottleneck isn’t simulation at all. If inputs like power maps or material data are the real gap, a faster solver won’t fix it, and I’d say so. Being honest about fit is what makes my recommendation credible when I do say it’s a fit.

</details>

### 🔵 Level 1: “How would you tell that to sales, who want the deal?”

<details>
<summary><b>Answer</b></summary>

With data and an alternative: what we can win now within the account, and what it needs from the roadmap. Sales benefits more from a credible pipeline than from a PoC we’re likely to lose.

</details>

---

## Q13. Product feedback

**“How would you feed customer insights back to product?”**

> 평가 포인트: JD의 ‘key feedback channel’ 역할. 요청이 아니라 근본 문제를 전달하는지.

<details>
<summary><b>Model answer</b></summary>

Structured, not anecdotal. For each request I’d capture the underlying problem rather than just the feature asked for, which customers raised it, its revenue or strategic weight, and the workaround they use today. I’d review it regularly with product, grouped by theme.

The most valuable feedback is often workflow friction, such as how inputs are prepared or how results get into their existing reports, rather than solver features.

</details>

### 🔵 Level 1: “Two major customers want conflicting things.”

<details>
<summary><b>Answer</b></summary>

Go back to the underlying problems first; often one design solves both. If not, prioritize by strategic impact and how broadly it generalizes, and be transparent with both customers about timing.

</details>

---

## Q14. Executive pitch

**“Explain an HBM thermal risk to a business executive in 60 seconds.”**

> 평가 포인트: JD의 ‘elite communication’. 물리를 한 문장으로 줄이고 의사결정으로 끝내는지.

<details>
<summary><b>Model answer</b></summary>

Our accelerator’s memory sits right next to the hottest chip, and it’s stacked like a tower, so heat from the bottom layers has to climb through all the others. Above about 85 degrees, the memory has to refresh twice as often, which costs bandwidth and power, so the end customer gets a slower product.

Today we’re at **[X °C]**, with **[Y degrees]** of margin. Option A fixes it in packaging for **[cost]**. Option B changes the floorplan and costs **[schedule]**. I recommend A, because it protects the launch date.

</details>

### 🔵 Level 1: “How do you adapt when the audience is mixed?”

<details>
<summary><b>Answer</b></summary>

Lead with business impact and the decision, keep the physics to one sentence, and have the technical backup ready for questions. Engineers in the room will ask for it; executives won’t have to sit through it.

</details>

---

## Q25. Competitors 🆕

**“How would you position Vinci against incumbent tools from Ansys, Siemens or Cadence?”**

> 평가 포인트: JD의 ‘competitive technologies’. 경쟁사를 깎아내리지 않고 기존 워크플로에 들어가는 전략을 말하는지.

<details>
<summary><b>Model answer</b></summary>

I wouldn’t lead by attacking incumbents. Customers have years invested in Ansys, now part of Synopsys, and in Siemens and Cadence tools, and their sign-off flows depend on them.

I’d position Vinci where it adds the most value with the least disruption: upstream design exploration, and high-resolution analysis that’s impractical today, running hundreds of variants in the time a legacy flow runs a few. As trust builds through correlation against their own references, the scope expands naturally. The message is “explore more, earlier,” not “throw away your tools.”

</details>

### 🔵 Level 1: “What if a big vendor adds AI to its own tools?”

<details>
<summary><b>Answer</b></summary>

They will, and that validates the market. Then the differentiators become accuracy outside any training distribution, not needing customer data, speed at full resolution, and how well it fits the workflow. My job would be to make those differences visible on the customer’s own cases.

</details>

### 🟠 Level 2: “A customer asks why they shouldn’t build their own ML surrogate in-house.”

<details>
<summary><b>Answer</b></summary>

Some will try, and it can work for a narrow product family. The cost is generating training data with the slow solver for every new design space, maintaining the model, and the risk of silent failure outside the training range. I’d acknowledge the option and compare total cost and risk honestly.

</details>

---

## Q26. Korean customers 🆕

**“How does working with Korean or Asian customers differ from the US?”**

> 평가 포인트: 이 포지션을 한국에 두는 이유 그 자체. 고정관념이 아니라 실제 의사결정 구조로 설명하세요.

<details>
<summary><b>Model answer</b></summary>

A few differences matter. Decisions are often made by consensus across teams and levels, so a strong engineering champion isn’t enough. You need alignment up the hierarchy, which takes more meetings and more patience.

Reliability carries a lot of weight. Keeping every small promise builds the trust that wins the next evaluation. Data security is usually stricter, so deployment and data handling come up early. And language matters: materials and training in Korean lower the barrier for working-level engineers, even when management is comfortable in English.

</details>

### 🔵 Level 1: “How would you help the US team understand this?”

<details>
<summary><b>Answer</b></summary>

By making the customer’s process visible: who the stakeholders are, where we are in the decision chain, and what the next gate is. Then forecasts are realistic, and headquarters doesn’t read a longer cycle as a lost deal.

</details>

### 🟠 Level 2: “What about Taiwan or Japan?”

<details>
<summary><b>Answer</b></summary>

Each market is different, and I wouldn’t assume a Korean playbook transfers. I’d partner with local sales and hire or work with people who know those ecosystems, while keeping the technical playbook, meaning benchmarks and PoC structure, common across the region.

</details>

---

## Q27. Demo went wrong 🆕

**“Tell me about a demo or presentation that went wrong.”**

> 평가 포인트: 압박 상황에서의 침착함과 후속 조치. JD의 컨퍼런스 발표와 라이브 데모 업무와 연결됩니다.

<details>
<summary><b>Model answer</b></summary>

During **[a review with senior management / a vendor evaluation]**, **[the model failed to load / the results looked wrong live]**. I stayed calm, explained what we were seeing, switched to **[a pre-computed backup result]**, and committed to follow up with the root cause within **[a day]**. I did, and **[outcome]**.

Since then, I always have pre-computed results and a backup plan for every live demo.

</details>

### 🔵 Level 1: “How do you prepare for a high-stakes demo?”

<details>
<summary><b>Answer</b></summary>

Rehearse in the exact environment, pre-run every case, prepare for the three questions most likely to derail it, and know the one message I want the audience to leave with. If the demo uses the customer’s data, I validate the inputs with their engineer beforehand.

</details>

---

## Q28. Threatened engineer 🆕

**“A customer engineer feels threatened that AI will replace their job. How do you handle it?”**

> 평가 포인트: 기술 도입의 ‘사람’ 문제를 다룰 수 있는지. 실제 현장에서 PoC를 막는 숨은 원인입니다.

<details>
<summary><b>Model answer</b></summary>

I’d take it seriously, because it’s a real feeling. I’d position the tool as something that makes their expertise more valuable, not less. The tool runs the simulations; the engineer still decides what to ask, which assumptions are valid, and what the results mean for the design.

In practice, engineers who adopt early become the go-to experts in their organizations. I’d invite them to lead the evaluation, so it becomes their success.

</details>

### 🔵 Level 1: “What if they quietly undermine the PoC?”

<details>
<summary><b>Answer</b></summary>

I’d keep the evaluation transparent, with agreed metrics and shared results, so the outcome doesn’t depend on one person. And I’d keep engaging them directly. Resistance often fades once someone feels heard and gets credit.

</details>

---

[← 목차로](README.md)
