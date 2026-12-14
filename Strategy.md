Step 1. 당황하지 않고 물리적 가정(Assumptions)부터 좁히기 (시간 벌기 + 시니어의 노련함 어필)
🗣️ "That’s a great practical problem. Before writing down the equations (or code), let me quickly state my simplifying assumptions so we keep it tractable—shall we assume steady-state 1D/2D with constant properties first, and then discuss how to extend it to transient or non-linear μ(T)?"
(좋은 문제네요. 수식/코드를 적기 전에 문제를 명확히 하기 위해 가정을 먼저 말씀드리겠습니다. 우선 물성치가 일정한 정상상태 1D/2D로 시작해서, 과도상태나 비선형 물성치로 확장하는 순서로 갈까요?)

효과: 어려운 3D 비선형 문제를 내가 풀기 쉬운 가장 단순한 1D/선형 문제로 합법적으로 다운그레이드시키는 마법의 문장입니다. 면접관의 99%는 *"Yes, start simple"*이라고 답합니다.

Step 2. 칠판/채팅창에 수식보다 ‘에너지/질량 보존 밸런스’를 말로 먼저 선언하기
🗣️ "At the core, this comes down to an energy balance between [Solid Conduction] and [Fluid Advection]. Let me write out the control volume balance first."

효과: 미분방정식 부호(+,-) 하나 틀리는 것보다, 보존 법칙(Conservation Law)의 물리적 의미를 정확히 짚는 것이 훨씬 높은 점수를 받습니다.

Step 3. 코딩 시 문법(Syntax)이 기억 안 날 때 자연스럽게 넘어가는 화법
🗣️ "In production, I’d check the exact PyTorch/SciPy API signature, so I’ll write this part in clean Pythonic pseudocode to focus on the numerical logic and vectorization."
(실무에서는 정확한 API 문서를 확인하겠지만, 지금은 수치적 로직과 벡터화에 집중하기 위해 깔끔한 파이썬 의사코드 형태로 작성하겠습니다.)


① [가장 빈출] D2C 콜드플레이트 총 열저항($R_{th,total}$) 분해 및 칩 온도(T_j) 유도
Q: "Write down how you estimate max junction temperature (T_j) from coolant inlet temperature (Tᵢₙ) for a cold plate."
타이핑할 수식 (채팅창/메모장용):

 text

 T_j = T_in + Q * (R_calorimetric + R_conv + R_cond + R_TIM)
1) R_calorimetric (Sensible heat rise) = 1 / (m_dot * c_p)
2) R_conv (Microchannel convection)    = 1 / (eta_o * h * A_wet), where h = Nu * k_f / D_h
3) R_cond (Cold plate base + Lid)      = t_base / (k_Cu * A_eff)
4) R_TIM (Bond-line + Contact)         = BLT / (k_TIM * A_die) + R_contact / A_die

🗣️ 설명 멘트 (킬러 포인트):
"Many junior engineers forget the calorimetric resistance ($1 / \dot{m}c_p$)—which is the bulk coolant temperature rise from inlet to outlet. Also, for non-uniform hotspots, I multiply the conductive terms by a spreading resistance factor (Ψ_(sp))."

② 마이크로채널 유동: 수력직경(D_h), 압력 강하(ΔP), 펌핑 파워($P_{pump}$) 유도
Q: "If we halve the microchannel width to increase surface area, what happens to pressure drop (ΔP) and pumping power at a fixed flow rate?"
타이핑할 수식:

 text

 Hydraulic Diameter: D_h = 4*A_c / P = 2*W*H / (W + H)  (If H >> W, D_h ≈ 2*W)
Laminar Friction Factor: f = C / Re = C * mu / (rho * u * D_h)
Pressure Drop: dP = f * (L / D_h) * (0.5 * rho * u^2)  --> scales as u / D_h^2
At fixed total volumetric flow rate Q_total, if width W is halved:
--> dP increases by ~4x to 8x, and Pumping Power (P_pump = Q_total * dP) spikes accordingly!

🗣️ 설명 멘트 (킬러 포인트):
"Because microchannels are mostly laminar, f ∝ 1/Re. Substituting this into Darcy-Weisbach shows that ΔP scales inversely with D_h² (or D_h³ for fixed channel count). That's why we hit a hard hydraulic wall if we make channels too narrow without splitting the manifold into a two-pass or split-flow Z/U-type layout."

③ CHT 고체-유체 경계면(Interface) 조건 & 1D 과도상태(Transient) RC 방정식
Q: "What are the exact mathematical boundary conditions at the solid-fluid interface in CHT, and how do you write a transient thermal node?"
타이핑할 수식:

 text

 [CHT Interface at wall y = 0]
1) Temperature continuity:  T_solid|_w = T_fluid|_w
2) Heat flux continuity:   -k_solid * (dT_s / dn) = -k_fluid * (dT_f / dn) = h * (T_w - T_bulk)

[Transient Lumped RC Node]
C_th * (dT / dt) = Q_gen(t) - (T - T_coolant) / R_th
--> Solution for step power: T(t) = T_0 + Q * R_th * (1 - exp(-t / tau)), where tau = R_th * C_th

💻 3. 기습 코딩(Live Coding) 대비: 외워두면 끝나는 ‘2개 템플릿 (15줄)’
라이브 코딩이 나오면 100% ① 1D/2D 유한차분(FDM) 열전도 솔버 구현 아니면 ② PyTorch PINN / Surrogate Loss 함수 작성 중 하나입니다. 아래 두 개의 15줄짜리 코드를 눈에 익혀 두시면 어떤 변형 문제도 즉시 타이핑할 수 있습니다.
💻 템플릿 A: 2D 정상상태 열전도(Heat Conduction with Hotspot) FDM 솔버 (NumPy 벡터화 버전)
for-loop 없이 NumPy 슬라이싱(1:-1)으로 짰기 때문에 면접관이 보자마자 "실제 과학 계산 코딩을 제대로 해본 사람"이라고 감탄하는 코드입니다.

 python

 import numpy as np

def solve_2d_conduction(N=50, L=0.01, k=400.0, h=10000.0, T_inf=300.0):
  dx = L / (N - 1)
  T = np.ones((N, N)) * T_inf
  q_vol = np.zeros((N, N))
  q_vol[N // 3 : 2 * N // 3, N // 3 : 2 * N // 3] = (
      1e9  # Central Hotspot [W/m^3]
  )

  # Vectorized Jacobi / Gauss-Seidel Iteration
  for _ in range(2000):
    T_old = T.copy()
    # Interior nodes: Discrete Laplacian + Heat Source
    T[1:-1, 1:-1] = 0.25 * (
        T_old[2:, 1:-1]
        + T_old[:-2, 1:-1]
        + T_old[1:-1, 2:]
        + T_old[1:-1, :-2]
        + (dx**2 / k) * q_vol[1:-1, 1:-1]
    )
    # Top boundary: Convective cooling (-k dT/dy = h(T - T_inf))
    Bi = h * dx / k  # Biot number at grid scale
    T[-1, :] = (T[-2, :] + Bi * T_inf) / (1.0 + Bi)
    if np.max(np.abs(T - T_old)) < 1e-5:
      break
  return T

 🗣️ 코딩하며 던질 한마디: "Notice how I used NumPy array slicing instead of nested Python for-loops for performance, and used the grid-level Biot number (Bi = hΔx / k) to enforce the Robin convective boundary condition on the top cold-plate surface."

💻 템플릿 B: PyTorch autograd 기반 2D 대류-확산(Advection-Diffusion) PINN Loss 함수
"PINN을 직접 짜봤다고 하셨는데, PyTorch에서 PDE 잔차(Residual) 구하는 부분만 간단히 짜보시겠어요?"라고 물었을 때 바로 칠 수 있는 12줄 코드입니다.

 python

 import torch

def pinn_thermal_loss(model, x, y, u, v, alpha, T_data, x_data, y_data):
  x.requires_grad_(True)
  y.requires_grad_(True)
  T = model(torch.cat([x, y], dim=1))

  # 1st derivatives via autograd
  dT_dx = torch.autograd.grad(
      T, x, torch.ones_like(T), create_graph=True
  )[0]
  dT_dy = torch.autograd.grad(
      T, y, torch.ones_like(T), create_graph=True
  )[0]
  # 2nd derivatives (Laplacian)
  d2T_dx2 = torch.autograd.grad(
      dT_dx, x, torch.ones_like(dT_dx), create_graph=True
  )[0]
  d2T_dy2 = torch.autograd.grad(
      dT_dy, y, torch.ones_like(dT_dy), create_graph=True
  )[0]

  # Steady Advection-Diffusion PDE Residual: u*dT/dx + v*dT/dy - alpha*(d2T/dx2 + d2T/dy2) = 0
  pde_residual = u * dT_dx + v * dT_dy - alpha * (d2T_dx2 + d2T_dy2)
  loss_pde = torch.mean(pde_residual**2)
  loss_data = torch.mean((model(torch.cat([x_data, y_data], dim=1)) - T_data) ** 2)

  return loss_pde + 10.0 * loss_data

 🗣️ 코딩하며 던질 한마디: "The critical detail in PyTorch PINNs is setting create_graph=True inside torch.autograd.grad so that higher-order spatial derivatives remain connected to the computational graph during backpropagation."

💡 요약: 인터뷰 당일 마인드셋
기습 수식/코딩은 ‘합격 시그널’입니다: 면접관이 관심이 없으면 45분 내내 이력서 얘기만 하다가 끝냅니다. 수식이나 코드를 물어본다는 것은 오창훈 님을 기술적으로 깊이 검증해 바로 다음 라운드(팔로알토 본사 팀 인터뷰)로 올리겠다는 뜻입니다.

완벽한 암기보다 ‘차원 분석(Dimensional Analysis)’과 ‘극한값 체크(Sanity Check)’: 수식을 적은 뒤 *"Let me quickly check the units and limiting cases—if flow rate $\dot{m} \to \infty$, convective resistance goes to zero and we are bounded by TIM conduction"*이라고 한마디 덧붙이시면 MIT 박사다운 완벽한 마무리가 됩니다!
