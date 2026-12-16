열해석 기술
가장 깊게 파고들 가능성이 높은 영역입니다. Level 3까지 막힘없이 가면 ‘전문가 수준’이라는 JD 요건을 증명하게 됩니다.
질문을 읽고 먼저 소리 내어 답해 본 뒤 Model answer를 펼쳐 비교하세요. 꼬리질문은 🔵 Level 1, 🟠 Level 2, 🔴 Level 3 순서로 깊어집니다. [굵은 괄호] 부분은 본인 경험과 수치로 바꿔 넣을 자리이고, 🆕는 추가된 질문입니다.
← 목차로
질문 목록
Q4. θJA, θJC, ΨJT
Q5. 2.5D/3D, HBM
Q6. Transient
Q7. Warpage
Q8. Sim vs. measurement
Q9. Multiscale
Q21. Model setup 🆕
Q22. Cooling choice 🆕
Q23. Effective conductivity 🆕
Q24. Leakage feedback 🆕
---
Q4. θJA, θJC, ΨJT
“Walk me through the heat flow path in a flip-chip package. What are θJA, θJC and ΨJT, and when would you use each?”
> 평가 포인트: 기본기. 세 지표의 정의뿐 아니라 ‘언제 쓰면 안 되는지’를 아는지.
<details>
<summary><b>Model answer</b></summary>
In a lidded flip-chip package, heat generated in the active layer spreads through the silicon, crosses TIM1 into the lid, then TIM2 into the heatsink or cold plate, and finally into air or coolant. A smaller fraction goes down through the bumps, substrate and solder balls into the board.
θJA is junction-to-ambient under a standardized JEDEC environment, still or forced air on a defined test board. It’s useful for comparing packages, but not for designing a system, because it depends heavily on the board and airflow.
θJC is junction-to-case, assuming essentially all heat leaves through the case surface. It’s appropriate when a heatsink dominates, and today it’s usually measured with the transient dual interface method in JESD51-14.
ΨJT is a characterization parameter, not a true thermal resistance. It relates junction temperature to the top-of-package temperature when heat flows in multiple directions, so it’s what you use to estimate junction temperature from a thermocouple on a real board.
</details>
🔵 Level 1: “In a modern high-power package, which resistance dominates?”
<details>
<summary><b>Answer</b></summary>
Usually the interfaces and spreading. For a high-power die, conduction through the silicon itself is small. TIM1 bond line and its contact resistance, spreading in the lid, and the TIM2 or cold-plate interface typically dominate. That’s why moving from a polymer TIM to indium or liquid metal can be worth several degrees, and why bond-line thickness control matters as much as the nominal conductivity on a datasheet.
</details>
🟠 Level 2: “Why is a single θJC number misleading for a die with hotspots?”
<details>
<summary><b>Answer</b></summary>
θJC assumes uniform heat flux. With a non-uniform power map, the local hotspot can be well above what an average resistance predicts, because spreading resistance depends on the size of the heat source. A small hotspot at high local flux behaves very differently from the same total power spread across the die. So for real design decisions you need the actual power map, not a single number.
</details>
🔴 Level 3: “How would you build a compact thermal model for a customer’s system-level simulation?”
<details>
<summary><b>Answer</b></summary>
The simplest is the two-resistor model, θJC and θJB, which is fine for early estimates. When the customer’s environment differs from standard test conditions, I’d use a DELPHI-style network: a multi-node resistor network calibrated against a detailed model across a set of different boundary conditions, so it stays accurate regardless of the environment. I’d validate it on boundary conditions that were not used in calibration and report the worst-case error.
</details>
---
Q5. 2.5D/3D, HBM
“Why is thermal management so difficult for 2.5D/3D ICs and HBM?”
> 평가 포인트: 이 포지션의 핵심 도메인. 한국 고객(메모리, 패키징) 관점에서 가장 중요한 질문일 가능성이 높습니다.
<details>
<summary><b>Model answer</b></summary>
There are three main reasons.
First, stacking. In 3D, heat from the lower dies must pass through every die and bonding layer above them. In HBM, the underfill or molded underfill between DRAM dies has a thermal conductivity of around 1 W/m·K or less, compared with roughly 150 for silicon, so those thin layers dominate the vertical path.
Second, different temperature limits next to each other. DRAM is sensitive: above 85 °C, refresh typically has to double, which costs bandwidth and power. Meanwhile, the logic die beside it on the interposer may run hotter. So thermal crosstalk between the accelerator and the HBM stacks becomes a real design constraint.
Third, the geometry is multiscale and anisotropic. TSVs, microbumps and BEOL layers give very different in-plane and through-plane conductivities, and modeling them explicitly makes the mesh explode.
</details>
🔵 Level 1: “How does hybrid bonding change the picture?”
<details>
<summary><b>Answer</b></summary>
Bonding copper to copper directly removes the bump-plus-underfill layer, so the inter-die thermal resistance drops and stacks can get thinner. But it doesn’t remove the fundamental problem: the bottom of the stack is still farthest from the heatsink, and higher stack counts keep adding resistance.
</details>
🟠 Level 2: “What mitigation options would you suggest to a customer?”
<details>
<summary><b>Answer</b></summary>
At the package level: dummy or thermal bumps and thermal TSVs to add vertical paths, higher-conductivity underfill, and a better TIM1. At the floorplan level: moving hot logic blocks away from the HBM edge, or adjusting spacing on the interposer. At the system level: better cold-plate design or liquid cooling.
The real question is which lever buys the most degrees per dollar and per week of schedule. That’s exactly where fast simulation helps, because you can sweep dozens of options instead of three.
</details>
🔴 Level 3: “How would you model TSVs and the BEOL without exploding the mesh?”
<details>
<summary><b>Answer</b></summary>
Homogenize them. Replace the TSV array or the BEOL stack with an equivalent block that has anisotropic effective conductivity: high in-plane for metal-rich layers, and a through-plane value calibrated from a detailed unit-cell model. The trade-off is that you lose local gradients near individual features, so for regions of interest you use sub-modeling: a detailed local model driven by boundary conditions taken from the global model.
</details>
🔴 Level 3: “What does backside power delivery do to thermal?”
<details>
<summary><b>Answer</b></summary>
It moves the power network to the back of a heavily thinned die that’s bonded to a carrier wafer. That removes much of the bulk silicon that used to spread heat laterally, and it adds layers in the heat path. Hotspots become sharper, so it’s generally seen as making thermal harder, not easier, and it raises the value of fine-resolution simulation.
</details>
---
Q6. Transient
“When do you need a transient analysis rather than steady state?”
> 평가 포인트: 시간 상수의 스케일 감각, 실제 워크로드와의 연결. JD에 ‘steady-state and transient’가 명시되어 있습니다.
<details>
<summary><b>Model answer</b></summary>
Whenever the workload changes faster than the thermal system’s time constants, or whenever the peak, not the average, drives the risk.
Time constants span orders of magnitude: roughly milliseconds for on-die hotspots, seconds for the package, and tens of seconds to minutes for the heatsink and system. An AI accelerator with bursty workloads, or turbo and DVFS behavior, can create junction peaks well above the steady-state value at the same average power.
Transient analysis is also essential for designing throttling policies, for power-cycling reliability, and for test-based thermal characterization.
</details>
🔵 Level 1: “How do you characterize a package’s transient behavior experimentally?”
<details>
<summary><b>Answer</b></summary>
With thermal transient testing: apply a power step and measure junction temperature through a temperature-sensitive parameter, typically a diode’s forward voltage. From that response you derive the structure function, which plots cumulative thermal resistance against cumulative thermal capacitance. Each layer of the heat path shows up as a distinct region, so you can spot a degraded die attach or TIM and calibrate the simulation layer by layer.
</details>
🟠 Level 2: “Foster versus Cauer networks: what’s the difference?”
<details>
<summary><b>Answer</b></summary>
Both can fit the same thermal impedance curve. A Foster network is mathematically convenient, but its internal nodes have no physical meaning, so you can’t simply connect it to another network like a heatsink model. A Cauer network maps to physical layers, so it can be chained, and structure functions are derived from the Cauer form.
</details>
🟠 Level 2: “What pitfalls are common in transient simulations?”
<details>
<summary><b>Answer</b></summary>
A time step too coarse to capture fast hotspots; missing temperature-dependent material properties; ignoring leakage power that rises with temperature; and starting from the wrong initial condition, for example ambient instead of a pre-heated steady state. I always check results against a steady-state run at the average power as a sanity check.
</details>
---
Q7. Warpage
“How do thermal behavior and warpage interact?”
> 평가 포인트: Vinci의 thermo-mechanical 제품과 직결. 우대사항인 FEA/stress 역량을 보여줄 기회입니다.
<details>
<summary><b>Model answer</b></summary>
Warpage is fundamentally a CTE-mismatch problem driven by temperature change. Silicon is around 2.6 ppm/K, copper about 17, organic substrates in the mid-teens in-plane, and mold compounds change dramatically above their glass transition temperature.
During reflow, peaking around 250 °C for lead-free solder, and during operating temperature swings, each material wants to expand differently, so the stack bends. Excessive warpage at reflow causes non-wets and bridging; in operation, it drives stress in bumps, cracking and delamination.
So thermal and mechanical can’t be treated separately: the temperature field from the thermal analysis is the load for the warpage analysis.
</details>
🔵 Level 1: “Why isn’t a linear elastic model enough?”
<details>
<summary><b>Answer</b></summary>
Mold compounds and underfills are viscoelastic: their stiffness depends on time and temperature and drops sharply above Tg. Solder creeps. And the stress-free reference temperature matters, because the stack is assembled at elevated temperature, so room-temperature warpage reflects the whole process history. A linear elastic model with one reference temperature can get the sign right and the magnitude wrong.
</details>
🟠 Level 2: “How do you validate a warpage model?”
<details>
<summary><b>Answer</b></summary>
Measure with shadow moiré or digital image correlation across a temperature profile that mimics reflow, then compare the full warpage-versus-temperature curve, not just the room-temperature value. Matching the shape, convex versus concave, at each temperature tells you whether the material model is right, not just whether one number happens to match.
</details>
🟠 Level 2: “Why is warpage getting worse in AI packages?”
<details>
<summary><b>Answer</b></summary>
Larger interposers and substrates, more silicon relative to organic material, and multiple HBM stacks around a large die. A larger span amplifies deflection for the same curvature, and the material mix keeps growing. That’s why full-package thermo-mechanical simulation at fine resolution is a real bottleneck today.
</details>
---
Q8. Sim vs. measurement
“Your simulation and measurement disagree by more than 10%. What do you do?”
> 평가 포인트: 체계적 디버깅 순서. 실무 깊이가 가장 잘 드러나는 질문이며, 고객 PoC에서 실제로 매번 벌어지는 상황입니다.
<details>
<summary><b>Model answer</b></summary>
I work through it in the order that most often explains the gap.
First, power. Is the actual dissipated power, and its spatial distribution, what I assumed? Leakage rises steeply with temperature, so a model with fixed power can underpredict.
Second, boundary conditions: heat transfer coefficients, airflow, cold-plate flow rate and inlet temperature.
Third, materials and interfaces. TIM bond-line thickness and contact resistance are usually the biggest unknowns, and silicon’s conductivity itself drops by roughly a quarter between room temperature and 100 °C.
Fourth, the measurement. Where is the sensor relative to the hotspot, and is the thermocouple attachment itself adding error?
Only after that do I look at mesh and solver settings. I verify mesh convergence early, so it’s rarely the culprit. Then I change one variable at a time and document it, because the goal is a calibrated model the team trusts, not a curve fit.
</details>
🔵 Level 1: “Give me a real example.”
<details>
<summary><b>Answer</b></summary>
On [product], our model underpredicted [junction temperature by X °C]. Following that order, power and boundary conditions checked out, but [cross-sections showed the TIM bond line was 2x thicker than nominal / the sensor sat away from the hotspot]. After updating [that input], the error dropped to [Y%], and we added [that check] to our standard procedure.
</details>
🟠 Level 2: “The customer insists their measurement is right and our tool is wrong. Now what?”
<details>
<summary><b>Answer</b></summary>
I’d start by agreeing on the reference. Measurement has uncertainty too, so I’d ask for the setup details and run a sensitivity study showing how much each uncertain input moves the result. Often both are within the uncertainty band, and the conversation shifts to which inputs to pin down. If our tool is genuinely wrong, I want to know, and that goes straight to the product team with a reproducible case.
</details>
🔴 Level 3: “How do you decide when a model is good enough?”
<details>
<summary><b>Answer</b></summary>
When it’s accurate enough for the decision it supports. For early floorplanning, a few degrees is fine. For sign-off margin near a reliability limit, you need much tighter agreement. I’d define that threshold with the customer before the work starts, so “good enough” isn’t argued after the fact.
</details>
---
Q9. Multiscale
“How do you handle multiscale problems, with nanometer features inside a millimeter-scale package?”
> 평가 포인트: 기존 워크플로의 고통을 정확히 아는지. Vinci의 가치 제안과 가장 직접 연결되는 질문입니다.
<details>
<summary><b>Model answer</b></summary>
Traditionally with a hierarchy: a homogenized global model with effective anisotropic properties, sub-models that zoom into regions of interest, and compact models at the system level. Each step trades fidelity for tractability.
The pain points are meshing effort, often days of setup for one advanced package; loss of local detail from homogenization; and the fact that you can afford only a handful of design points.
That’s exactly the gap I understand Vinci is targeting: resolving fine detail on real geometries without the traditional meshing workflow, fast enough to explore many variants.
</details>
🔵 Level 1: “What information do you lose when you homogenize?”
<details>
<summary><b>Answer</b></summary>
Local gradients and peak temperatures near discrete features: a TSV cluster, a dense via field under a hotspot, a void in the underfill. Averages can hide exactly the peak that matters for reliability.
</details>
🟠 Level 2: “How would you prove to a customer that our high-resolution result is right?”
<details>
<summary><b>Answer</b></summary>
Start where both tools can run. Pick a sub-region they already trust, with a converged high-fidelity reference or measured data, and compare peak value, hotspot location and gradients. Then extend to the full package, where the legacy tool can’t go. Credibility comes from agreement on the overlap.
</details>
---
Q21. Model setup 🆕
“Walk me through how you’d set up a package-level thermal model from scratch.”
> 평가 포인트: 실무 프로세스 전체를 체계적으로 설명할 수 있는지. 고객 PoC에서 입력 데이터를 받을 때 그대로 쓰이는 지식입니다.
<details>
<summary><b>Model answer</b></summary>
I’d go in five steps.
First, define the question: which temperature, under what operating condition, to what accuracy. That decides how much fidelity I need.
Second, gather inputs: geometry and layer stack-up, material properties including anisotropy and temperature dependence, power maps at the right resolution, and boundary conditions.
Third, simplify deliberately. Keep everything in the main heat path at full fidelity, homogenize what isn’t, and write down every simplification.
Fourth, mesh and check convergence on the quantity I actually care about, not just global energy balance.
Fifth, sanity-check before trusting it: energy balance, a hand calculation with a resistance network, and comparison against any measured data.
</details>
🔵 Level 1: “Which inputs are most often wrong?”
<details>
<summary><b>Answer</b></summary>
Power maps and interface properties. Power maps are often provided at block level when the real hotspot is much smaller, or for a different workload than the one being evaluated. Interfaces, meaning TIM bond line, contact resistance and voids, are rarely measured for the specific build being modeled.
</details>
🟠 Level 2: “How do you check mesh convergence efficiently?”
<details>
<summary><b>Answer</b></summary>
Refine systematically, by a constant factor, and track the quantities that drive the decision: peak junction temperature and hotspot location. When the change between refinements is small relative to the accuracy I need, I stop. I refine locally around hotspots and thin layers instead of globally, which saves most of the cost.
</details>
🔴 Level 3: “Why are thin layers like TIMs tricky to mesh?”
<details>
<summary><b>Answer</b></summary>
They’re tiny in thickness but can dominate the thermal resistance. Meshing them with 3D elements forces either very high aspect ratios or huge element counts. Many tools let you represent them as a thin-layer or contact resistance instead, which is accurate as long as in-plane conduction within the layer is negligible.
</details>
---
Q22. Cooling choice 🆕
“Air cooling, cold plate, or immersion: how do you decide?”
> 평가 포인트: JD의 ‘cooling strategies’. AI 데이터센터 전환 맥락과 패키지-시스템 연계를 이해하는지.
<details>
<summary><b>Model answer</b></summary>
It comes down to heat flux, total power, and what the facility can support.
Air cooling is the simplest and cheapest, but it’s limited by heatsink size, fin efficiency, acoustics and airflow. At today’s AI accelerator powers, approaching or exceeding a kilowatt per device, it runs out of headroom.
Direct-to-chip cold plates remove heat far more effectively and are becoming standard in high-end AI servers, but they need coolant distribution infrastructure.
Immersion, single- or two-phase, handles very high densities across the whole board, but it changes serviceability, materials compatibility and facility design.
So I’d ask three questions: what’s the peak heat flux at the hotspot, what’s the rack-level power, and what does the customer’s data center already support?
</details>
🔵 Level 1: “What limits a cold plate’s performance?”
<details>
<summary><b>Answer</b></summary>
Often not the cold plate itself, but the interface stack between the die and the coolant: TIMs and the lid. After that, the convective resistance inside the plate, which depends on channel design, flow rate and the pressure drop the pump can support, and the coolant temperature rise when several devices sit in series.
</details>
🟠 Level 2: “Why consider two-phase cooling?”
<details>
<summary><b>Answer</b></summary>
Boiling absorbs heat as latent heat at nearly constant temperature, so it handles higher heat fluxes with more uniform temperatures. The trade-offs are system complexity, the critical heat flux limit, beyond which performance drops sharply, and fluid selection, including environmental concerns around some engineered fluids.
</details>
🔴 Level 3: “How do package design choices affect the cooling solution?”
<details>
<summary><b>Answer</b></summary>
Lid or lidless, the TIM1 choice, and die thickness all change the resistance before heat even reaches the cooler. Going lidless with direct die contact removes a layer, but raises mechanical and handling risks. That’s why package and system thermal need to be co-designed instead of handed off from one team to another.
</details>
---
Q23. Effective conductivity 🆕
“How do you determine the effective thermal conductivity of a layered substrate or interposer?”
> 평가 포인트: Vinci 제품의 ‘material characterization’ 기능과 직결. 직렬·병렬 모델을 바로 설명할 수 있는지.
<details>
<summary><b>Model answer</b></summary>
For a first estimate, I’d use parallel and series models. In-plane, the layers conduct in parallel, so the effective conductivity is the thickness-weighted average, dominated by the copper planes. Through-plane, the layers act in series, so it’s dominated by the low-conductivity dielectric.
That’s why a substrate can be an order of magnitude more conductive in-plane than through-plane. For real geometries with patterned copper and vias, I’d refine that estimate with a detailed unit-cell simulation and, where possible, with measurement.
</details>
🔵 Level 1: “How would you measure it?”
<details>
<summary><b>Answer</b></summary>
Through-plane, laser flash measures thermal diffusivity, which together with density and specific heat gives conductivity. In-plane needs a different specimen geometry or method. For packaged parts, I’d also back out effective properties by fitting a model to transient test data, such as a structure function.
</details>
🟠 Level 2: “What goes wrong if you use isotropic properties?”
<details>
<summary><b>Answer</b></summary>
You either overpredict vertical conduction, which makes the package look cooler than it is, or underpredict lateral spreading, which misplaces hotspots. The same applies to warpage: copper density varies from layer to layer, so effective CTE and stiffness vary too, and that changes the warpage shape.
</details>
---
Q24. Leakage feedback 🆕
“What is leakage-driven thermal runaway, and how do you model it?”
> 평가 포인트: 전기-열 연성 이해. PoC에서 레퍼런스 결과와 차이가 나는 흔한 원인이기도 합니다.
<details>
<summary><b>Model answer</b></summary>
Leakage power rises roughly exponentially with temperature. Higher temperature means more leakage, which means more heat: a positive feedback loop. Usually it converges to a higher equilibrium temperature than a fixed-power model predicts. If the cooling can’t remove heat faster than leakage grows, it diverges, and that’s thermal runaway.
To model it, you couple power and temperature. Start with nominal power, solve for temperature, update leakage at each location from the local temperature, and iterate until it converges, or detect that it doesn’t.
</details>
🔵 Level 1: “Why does this matter in a PoC?”
<details>
<summary><b>Answer</b></summary>
If the customer’s reference includes leakage feedback and our run uses fixed power, or the other way around, we’ll disagree by several degrees for reasons that have nothing to do with solver accuracy. Aligning on the power model is part of aligning inputs.
</details>
🟠 Level 2: “Where would you get the leakage-temperature relationship?”
<details>
<summary><b>Answer</b></summary>
From the design team’s power analysis at several temperature corners, or from silicon characterization data, then fit an exponential per block. Spatial resolution matters, because leakage concentrates exactly where temperature is highest.
</details>
---
← 목차로
