📌 [Vinci.ai] 45-Min 1st Round Interview — One-Page Master Cheat Sheet
1. Opening 30-Sec Pitch & Core Positioning
30-Sec Intro: "I hold a Ph.D. in MechE from MIT, worked at Tula Technology in Silicon Valley on real-time powertrain HIL and 1D/3D calibration, and currently serve as a Principal Research Engineer at Samsung Electronics. At Samsung, I lead 3D CHT and 1D loop modeling for AI server D2C liquid cooling, while building automated CAE pipelines and PyTorch PINN surrogates."

Bridge to Semiconductor Packaging (패키징 미경험 방어 논리):
"From a continuum physics standpoint, a 2.5D/3D chip package is an anisotropic, multi-scale conduction problem coupled to a convective cold-plate boundary. Package thermal models fail if they assume a uniform h on the lid—my work directly owns that exact Die/Lid → TIM → Cold Plate CHT interface."

2. Semiconductor Packaging Jargon Quick-Map (물성 & 병목 요약)

 Layer (Bottom → Top)	Key Terms & Physics	Thermal Conductivity (k) & CTE (α)	Core Bottleneck / Modeling Method
Substrate & Bumps	Organic Substrate, C4 Bumps, Underfill	k_(underfill) < 1 W/mK / α ≈ 16 ppm/K	Bottom heat path blocked (>90% heat goes UP)
Interposer (2.5D)	Silicon (CoWoS) vs. Organic/Glass	Si: k ≈ 130, α ≈ 2.6 / Glass: k ≈ 1.0	Large Interposer-to-Substrate CTE Mismatch → Warpage
3D Dies & Interconnect	Logic Die + HBM Stack (8–16 Hi), TSV, μBumps	Si: k ≈ 130 / Cu TSV: k ≈ 400	HBM Vertical R_(th) (Base die hotspot); Model via Anisotropic Tensor (k_(x,y) ≠ k_z)
TIM1 → Lid → TIM2	BLT (Bond-Line Thickness), Bare-die (Lidless)	k_(TIM) ≈ 3 ∼ 10 W/mK	Warpage → Non-uniform BLT, Pump-out, Delamination
D2C Cold Plate	Microchannels, Skived fins, Jet impingement	Cu: k ≈ 400 / Coolant: Water or PG25	Spatially varying h(x,y), Flow maldistribution, ΔP budget

 3. Technical Deep-Dive Keyword Tree (L1 → L5)

 Topic	L1–L2 (Core Concept)	L3–L4 (Advanced Numerical/Physics)	L5 (Production / Customer Signoff)
① Package ↔ Cold Plate Coupling	• Non-uniform power map q′′(x,y)
• TIM BLT change under warpage	• 1D-3D Co-simulation & Sub-modeling
• Anisotropic homogenization (k_x, k_y ≠ k_z)	• Sequential Weak Coupling (3D CHT T → FEA Warpage δ → Update R_(TIM)(x,y), 2–3 iters)
② Physics AI vs. Vinci Solver	• PINNs: fast sweep, brittle on new CAD
• CHT interface stiffness (k_s ≫ k_f)	• Non-dimensionalization (Re, Pr, Nu)
• SDF / GNN / Neural Operators for arbitrary CAD	• Soft loss leaks energy → Need Vinci’s Foundation Model (Warm-start) + GPU Solver ($\sum Q = 0$)
③ Hardcore CFD Fundamentals	• Microchannel: Laminar/Transitional (Re < 3000)
• k-ω SST with y⁺ < 1 (no wall functions)	• Temperature-dependent viscosity μ(T)
• Coupled p-u solver, 2nd-order upwind, AMG	• Two-phase boiling: CHF dry-out & Ledinegg instability
• Max velocity limit: Erosion (>2 ∼ 3 m/s) & $\dot{V}\Delta P \propto u^3$
④ Lab Validation & Calibration	• 80% error = B.C. heat loss & sensor time-constant	• Transient Z_(th)(t) & Cauer RC Structure Function (dC_(th)/dR_(th) isolates layer defects)	• Thermal Influence Matrix (A_(ij) = ΔTᵢ / Q_j) + Leakage loop (P_(leak) ∝ e^T)
• Decouple: Isothermal ΔP → Wilson Plot
⑤ Korea Principal Strategy	• Insider empathy (Samsung workflows)
• Python API wrapper into Icepak/Flotherm	• Bypass cloud IP block: Phase 1 Sanitized Proxy PoC → Phase 2 On-Prem/VPC	• 12% PoC gap? Audit legacy coarse mesh & B.C.s
• Send HQ math specs & DELPHI/2R compact models

 4. Surprise Math & Live-Coding Survival Box
Stall & Frame First: "Before writing equations, let me state my assumptions—shall we start with steady-state 1D/2D with constant properties, and then extend to transient or non-linear μ(T)?"

Equation 1 — Total Thermal Resistance Breakdown:
$$T_j = T_{\text{in}} + Q \cdot \Big( \underbrace{\frac{1}{\dot{m}c_p}}_{R_{\text{calorimetric}}} + \underbrace{\frac{1}{\eta_o h A_{\text{wet}}}}_{R_{\text{conv}}} + \underbrace{\frac{t_{\text{base}}}{k_{\text{Cu}} A_{\text{eff}}} \cdot \Psi_{\text{sp}}}_{R_{\text{cond + spreading}}} + \underbrace{\frac{\text{BLT}(x,y)}{k_{\text{TIM}} A_{\text{die}}} + \frac{R''_{\text{contact}}}{A_{\text{die}}}}_{R_{\text{TIM}}} \Big)$$

Equation 2 — Microchannel Scaling (D_h vs. ΔP):
D_h = 2WH/(W+H) ≈ 2W ⟹ f_(lam) = C/Re ⟹ ΔP = f (L/(D_h)) (ρu²/2) ∝ (μL u)/(D_h²) (Halving W spikes ΔP by 4 × ∼ 8 ×)

Equation 3 — CHT Interface & Transient RC Node:
T_s |_w = T_f |_w, -k_s ((∂T_s)/(∂n)) = -k_f ((∂T_f)/(∂n)) = h(T_w - T_b) | C_(th)(dT/dt) = Q(t) - (T - T_(cool))/(R_(th))

Live Coding Key Lines (NumPy FDM & PyTorch PINN):
2D FDM Vectorized Update: T[1:-1, 1:-1] = 0.25*(T[2:, 1:-1] + T[:-2, 1:-1] + T[1:-1, 2:] + T[1:-1, :-2] + (dx**2/k)*q_vol[1:-1, 1:-1]) / Top Robin BC: Bi = h*dx/k; T[-1, :] = (T[-2, :] + Bi*T_inf)/(1 + Bi)

PyTorch Autograd PDE Residual: dT_dx = torch.autograd.grad(T, x, torch.ones_like(T), create_graph=True)[0]

5. Compensation Defense & Closing Questions (Last 10 Mins)
Salary Defense (L1 → L3):
Deflect First: "My main focus is mutual technical fit. Could you share the approved base and equity band for this Principal role in Korea, and whether it’s structured via an EOR like Deel?"

If Pressed for Numbers: "Factoring in Vinci’s US benchmarks and what I’m leaving behind at Samsung, I’m looking for $170K–$210K USD base plus a competitive Series B equity grant, flexible on the cash-to-equity mix."

2 Killer Questions to Ask Them:
(Tech) "In CHT problems where solid conduction and fluid advection time scales differ by orders of magnitude, how does Vinci’s foundation model coupled with your GPU solver handle that interface without losing strict energy conservation?"

(Role) "In the Korean market over the next 6 months, what defines a 'home run'—landing package-level thermal signoff with memory/foundry teams, or expanding into board/system-level D2C cooling?"
