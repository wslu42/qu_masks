# Cyclops R1 公開專案概覽

## 1. 目的

`cyclops_R1` 是一個公開協作資料夾，用於整理一個非機密的設計討論：以 giant atom 風格的超導電路測試結構作為設計載具。

這個資料夾的目的，是建立一層可公開分享的技術參考資料，協助對齊：

- 公開層級的專案目標
- 設計需求收集方式
- 術語與模型假設
- 耦合模型的基本設定
- 模擬交接時需要的資訊
- tapeout 前需要釐清的開放問題

本資料夾**不應**包含客戶機密 layout、專有設計資料庫、mask data、未公開效能目標、私人客戶名稱，或任何受 NDA 約束的商務條件。

## 2. 公開專案描述

Cyclops R1 是一個經過去識別化的專案代號，代表一個超導電路測試結構：transmon 類型的人工原子，透過電容方式耦合到微波傳輸結構。

此設計的核心問題是：當微波結構不一定是單一模態的 readout resonator，而可能是 open feedline 或多點耦合網路時，應如何描述與估算 qubit 和微波環境之間的耦合。

本專案特別關注以下三種情境的差異：

1. transmon 耦合到離散 resonator mode，通常用單一耦合強度 \(g\) 描述。
2. transmon 耦合到 open feedline 或 continuum bath，此時更物理的量是 \(g(\omega)\)、spectral density \(J(\omega)\)，以及 radiative decay rate \(\Gamma_1\)。
3. giant atom 在同一條 feedline 上透過多個空間分離的耦合點耦合，此時有效耦合會因耦合點間的干涉而變成頻率相依。

## 3. 此公開資料夾的範圍

此資料夾可以包含：

- 非機密設計假設
- 去識別化或簡化後的電路示意圖
- 通用的耦合電容萃取說明
- 可公開的模擬流程筆記
- 設計需求收集時的開放問題
- 用於估算耦合的簡化解析公式

此資料夾不應包含：

- 客戶 GDS/OAS 檔案
- 完整的客戶特定 layout 截圖
- 專有 coupler 幾何
- wafer 或製程 recipe
- 未公開的元件效能資料
- 未經核准公開的 mask-ready layer mapping
- 任何受 NDA 約束的資訊

## 4. 關鍵物理問題

本專案的核心技術問題是：

> 當微波結構不是單一隔離 resonator mode，而可能是 open feedline 或 giant-atom 風格的多點耦合網路時，應如何定義並估算 qubit-microwave coupling strength？

對於單一模態 resonator，常見的 circuit-QED 耦合可寫成：

```math
g_r =
\frac{2e}{\hbar}
\frac{C_c}{C_\Sigma}
n_{01}
V_{r,\mathrm{zpf}}
```

其中：

- \(C_c\) 是局部 qubit-resonator 耦合電容
- \(C_\Sigma\) 是 qubit island 的總電容
- \(n_{01}=|\langle 0|\hat n|1\rangle|\) 是 transmon 的 charge matrix element
- \(V_{r,\mathrm{zpf}}\) 是 resonator 的 zero-point voltage

這個式子在微波結構具有明確的離散模態，且該模態有明確歸一化的 zero-point voltage 時，是有意義的。

但對 open feedline 而言，傳輸線支援的是連續模態。此時，單一 \(g_r\) 通常不是最穩健的設計量。比較合適的描述方式是：

```math
g(\omega)
```

或更直接地使用：

```math
J(\omega)=2\pi |g(\omega)|^2\rho(\omega)
```

以及：

```math
\Gamma_1(\omega_q)=J(\omega_q)
```

其中：

- \(g(\omega)\) 是 qubit 對 feedline 模態的頻率相依耦合振幅
- \(\rho(\omega)\) 是 feedline 的 mode density
- \(J(\omega)\) 是 spectral density
- \(\Gamma_1\) 是 qubit 輻射到 feedline 的 decay rate

## 5. 單點耦合推導

本節記錄 Cyclops R1 公開討論所使用的基準推導。

### 5.1 Transmon 耦合到單一 resonator mode

從電容交互作用開始：

```math
\hat H_\mathrm{int}=2e\beta\hat n\hat V_r
```

其中：

```math
\beta\approx\frac{C_c}{C_\Sigma}
```

對單一 resonator mode：

```math
\hat V_r=V_{r,\mathrm{zpf}}(\hat a_r+\hat a_r^\dagger)
```

在 transmon 的 two-level approximation 下：

```math
\hat n\rightarrow n_{01}(\hat\sigma^-+\hat\sigma^+)
```

因此：

```math
\hat H_\mathrm{int}=2e\frac{C_c}{C_\Sigma}n_{01}V_{r,\mathrm{zpf}}(\hat\sigma^-+\hat\sigma^+)(\hat a_r+\hat a_r^\dagger)
```

定義單一模態耦合強度：

```math
\hbar g_r=2e\frac{C_c}{C_\Sigma}n_{01}V_{r,\mathrm{zpf}}
```

得到：

```math
g_r=
\frac{2e}{\hbar}
\frac{C_c}{C_\Sigma}
n_{01}
V_{r,\mathrm{zpf}}
```

### 5.2 有限長傳輸線模態

對長度為 \(L\) 的有限傳輸線，單位長度電容為 \(c\)，單位長度電感為 \(\ell\)，相速度為 \(v\)，特性阻抗為 \(Z_0\)：

```math
v=\frac{1}{\sqrt{\ell c}}
```

```math
Z_0=\sqrt{\frac{\ell}{c}}
```

電壓算符可展開為：

```math
\hat V(x)=\sum_k V_{k,\mathrm{zpf}}(\hat a_k e^{ikx}+\hat a_k^\dagger e^{-ikx})
```

其中模態 zero-point voltage 可近似為：

```math
V_{k,\mathrm{zpf}}\sim\sqrt{\frac{\hbar\omega_k}{2cL}}
```

若 qubit 在位置 \(x_0\) 耦合到傳輸線：

```math
\hat H_\mathrm{int}=2e\frac{C_c}{C_\Sigma}\hat n\hat V(x_0)
```

代入模態展開後：

```math
\hat H_\mathrm{int}=
\sum_k
2e\frac{C_c}{C_\Sigma}n_{01}
V_{k,\mathrm{zpf}}
(\hat\sigma^+ + \hat\sigma^-)
(\hat a_k e^{ikx_0}+\hat a_k^\dagger e^{-ikx_0})
```

定義 mode-dependent coupling：

```math
g_k=
\frac{2e}{\hbar}
\frac{C_c}{C_\Sigma}
n_{01}
\sqrt{\frac{\hbar\omega_k}{2cL}}
```

位置相依性則由 phase factor 表示：

```math
g_k(x_0)=g_k e^{ikx_0}
```

### 5.3 Continuum limit

在 open-feedline limit：

```math
L\rightarrow\infty
```

模態指標變為連續，且：

```math
g_k\rightarrow g(\omega)
```

單一 continuum-mode amplitude 會依歸一化慣例而改變，因此更物理的量是 decay rate：

```math
\Gamma_1(\omega_q)=2\pi |g(\omega_q)|^2\rho(\omega_q)
```

對傳輸線環境而言，其 scaling 可概略寫成：

```math
\Gamma_1
\sim
\frac{(2e)^2}{\hbar}
\left(\frac{C_c}{C_\Sigma}\right)^2
n_{01}^2
\omega_q Z_0
```

此式凸顯下列設計依賴性：

- 較大的 \(C_c\) 會增加 radiative coupling
- 較大的 \(C_\Sigma\) 會降低耦合比例
- 較大的 \(n_{01}\) 會增加 charge coupling
- 較大的 \(Z_0\) 會增加 feedline voltage fluctuations
- 較大的 \(\omega_q\) 會提高相關的 vacuum-noise scale

## 6. 延伸至多點 giant-atom 耦合

對於耦合點位於 \(x_j\) 的 giant atom，單點耦合可作為局部 building block。有效耦合振幅是各耦合點的 coherent sum：

```math
g_\mathrm{eff}(\omega)=\sum_j g_j(\omega)e^{ik(\omega)x_j}
```

其中：

```math
k(\omega)=\frac{\omega}{v}
```

若每個局部耦合點的耦合強度約略正比於該處耦合電容 \(C_c^{(j)}\)，則：

```math
g_\mathrm{eff}(\omega)\propto
\sum_j C_c^{(j)}e^{ik(\omega)x_j}
```

對應的 spectral density scaling 為：

```math
J(\omega)\propto
\left|
\sum_j C_c^{(j)}e^{ik(\omega)x_j}
\right|^2
```

這種頻率相依的干涉效應，是 point-like atom 與 giant atom 之間最關鍵的差異。

## 7. 模擬詮釋方式

對 Cyclops R1 而言，capacitance extraction 與 circuit interpretation 應在概念上分開處理。

### 7.1 靜電萃取層

局部耦合電容 \(C_c\) 或 \(C_c^{(j)}\) 應視為由幾何決定的靜電量。它可透過 Q3D 或等效的 electrostatic solver 萃取。

建議公開層級可記錄的萃取量：

```text
C_sigma_fF
C_c_j_fF
C_q_total_fF
coupling_gap_um
coupling_length_um
coupling_point_index
coupling_point_x_um
feedline_cross_section_label
```

### 7.2 電路詮釋層

若是離散 resonator mode，萃取出的電容應透過下列量轉換為單一模態耦合：

```text
resonator_frequency
effective_resonator_capacitance
effective_resonator_impedance
zero_point_voltage
g_r
```

若是 open feedline，萃取出的電容應透過下列量詮釋：

```text
feedline_Z0
phase_velocity
g_omega
spectral_density_J_omega
radiative_decay_Gamma1
```

若是 giant atom，還需要加入：

```text
coupling_point_positions
relative_phase_delays
effective_interference_factor
g_eff_omega
J_omega
Gamma1_omega_q
```

## 8. 需要確認的公開設計假設

在進入 tapeout 層級工作前，下列假設應先在私有設計通道中確認；本公開資料夾只應保留去識別化後的摘要：

1. 微波結構預期是離散 resonator mode，還是 open feedline continuum。
2. qubit 對同一條 feedline 是單點、雙點，還是多點耦合。
3. 各耦合點的耦合電容是否相同，或刻意設計為不對稱。
4. 目標設計指標是 \(g_r\)、\(g(\omega)\)、\(J(\omega)\)、\(\Gamma_1\)，或某個干涉條件。
5. feedline impedance \(Z_0\) 與 phase velocity \(v\) 是來自 EM simulation、製程假設，還是先前校正資料。
6. 設計目標是在 qubit frequency 抑制或增強 radiative coupling。
7. 公開文件是否只呈現 synthetic example numbers。

## 9. 建議資料夾內容

```text
cyclops_R1/
├── 00_project_overview.md
├── 01_design_intake.md
├── 02_public_assumptions.md
├── 03_simulation_notes.md
└── figures/
    └── README.md
```

本文件作為 `00_project_overview.md` 使用。
