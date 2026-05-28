# Cyclops R1 模擬、萃取與耦合模型筆記

## 1. 文件目的

本文件整理 `cyclops_R1` 的公開版 simulation notes，重點是如何把幾何與靜電萃取結果轉換成可討論的 coupling model quantities。

此文件可包含 sanitized workflow、synthetic example、公開模型假設與符號推導。請勿放入未公開元件效能資料、客戶特定目標、專有幾何、confidential model parameters，或任何受 NDA 約束的內容。

## 2. Public simulation scope

| 項目 | 公開範圍 |
|---|---|
| Simulation type | Q3D / electrostatic extraction / circuit model / EM model / TBD |
| Geometry assumptions | synthetic 或 public-cleared |
| Material assumptions | public-level summary only |
| Output quantities | \(C_\Sigma\)、\(C_c^{(j)}\)、\(g_r\)、\(J(\omega)\)、\(\Gamma_1\) 等公開或 synthetic 結果 |
| Private exclusions | proprietary layout、mask-ready data、unpublished performance target |

## 3. Transmon 基礎估算

在計算 qubit-resonator 或 qubit-feedline coupling 前，需先確認 transmon 本身的基礎參數。這些參數會決定 charge matrix element \(n_{01}\)，進而影響 \(g_r\)、\(g(\omega)\)、\(J(\omega)\) 與 \(\Gamma_1\)。

### 3.1 基礎物理量

| 物理量 | 符號 | 來源 | 狀態 |
|---|---:|---|---|
| qubit island 總電容 | \(C_\Sigma\) | Q3D / capacitance extraction / circuit model | TBD |
| charging energy | \(E_C\) | Derived from \(C_\Sigma\) | TBD |
| Josephson energy | \(E_J\) | Junction design / target frequency / private model | TBD |
| Josephson-to-charging ratio | \(E_J/E_C\) | Derived | TBD |
| qubit transition frequency | \(\omega_{01}\) 或 \(\omega_q\) | Derived / target / spectroscopy | TBD |
| anharmonicity | \(\alpha\) | Derived / transmon model | TBD |
| charge matrix element | \(n_{01}\) | Derived / numerical diagonalization | TBD |

### 3.2 常用近似式

若以 transmon regime 作為初步估算，可使用下列近似式。所有數值應為 synthetic 或已核准公開。

```math
E_C=\frac{e^2}{2C_\Sigma}
```

```math
\hbar\omega_{01}\approx\sqrt{8E_JE_C}-E_C
```

```math
\alpha\approx-\frac{E_C}{\hbar}
```

```math
n_{01}\approx\left(\frac{E_J}{32E_C}\right)^{1/4}
```

以上公式適用於初步設計估算；若接近非標準 transmon regime，或 junction / capacitance network 較複雜，應以完整 circuit Hamiltonian diagonalization 或既有 validated model 取代單純近似式。

## 4. Coupling model interpretation

此處的重點是區分「局部靜電耦合電容」與「模式歸一化後的量子耦合」。Q3D 可提供 \(C_c\) 或 \(C_c^{(j)}\)，但 \(g_r\)、\(g(\omega)\)、\(J(\omega)\) 與 \(\Gamma_1\) 仍需根據 microwave-mode model 進一步詮釋。

### 4.1 離散 resonator mode

若微波結構支援明確的 resonator mode，且該 mode 有可歸一化的 zero-point voltage，可使用 single-mode model。

```math
g_r=
\frac{2e}{\hbar}
\frac{C_c}{C_\Sigma}
n_{01}
V_{r,\mathrm{zpf}}
```

所需量：

| 物理量 | 符號 | 來源 | 狀態 |
|---|---:|---|---|
| 耦合電容 | \(C_c\) | Q3D / EM extraction | TBD |
| qubit 總電容 | \(C_\Sigma\) | Q3D / circuit model | TBD |
| charge matrix element | \(n_{01}\) | Transmon model | TBD |
| resonator frequency | \(\omega_r\) | EM / circuit model | TBD |
| effective resonator capacitance | \(C_r^\mathrm{eff}\) | Mode normalization | TBD |
| zero-point voltage | \(V_{r,\mathrm{zpf}}\) | Derived | TBD |
| coupling strength | \(g_r\) | Derived | TBD |

備註：此模型假設 microwave structure 可被視為一個離散 harmonic mode。若該結構其實是 open feedline，則不應直接將局部 \(C_c\) 套入單一 resonator \(g_r\) 而忽略 continuum mode density。

### 4.2 Open feedline / continuum

若微波結構是 open transmission line，而不是單一隔離 resonator mode，應使用 continuum model。

mode-level coupling 可寫成：

```math
g_k=
\frac{2e}{\hbar}
\frac{C_c}{C_\Sigma}
n_{01}
\sqrt{\frac{\hbar\omega_k}{2cL}}
```

在 continuum limit 下，單一 \(g_k\) 會依賴 normalization convention，因此更穩健的公開設計量通常是：

```math
\Gamma_1(\omega_q)=2\pi |g(\omega_q)|^2\rho(\omega_q)
```

或以下 scaling：

```math
\Gamma_1
\sim
\frac{(2e)^2}{\hbar}
\left(\frac{C_c}{C_\Sigma}\right)^2
n_{01}^2
\omega_q Z_0
```

所需量：

| 物理量 | 符號 | 來源 | 狀態 |
|---|---:|---|---|
| 局部耦合電容 | \(C_c\) | Q3D / EM extraction | TBD |
| qubit 總電容 | \(C_\Sigma\) | Q3D / circuit model | TBD |
| charge matrix element | \(n_{01}\) | Transmon model | TBD |
| qubit frequency | \(\omega_q\) | Design target / model | TBD |
| feedline characteristic impedance | \(Z_0\) | EM / cross-section model | TBD |
| feedline phase velocity | \(v\) | EM / cross-section model | TBD |
| 單位長度電容 | \(c\) | EM / cross-section model | TBD |
| 單位長度電感 | \(\ell\) | EM / cross-section model | TBD |
| spectral density | \(J(\omega)\) | Derived | TBD |
| radiative decay rate | \(\Gamma_1\) | Derived | TBD |

### 4.3 Giant atom / 多點耦合

若同一個 qubit 在多個空間分離的位置耦合到同一條 feedline，應使用 giant-atom model。

有效耦合振幅：

```math
g_\mathrm{eff}(\omega)=\sum_j g_j(\omega)e^{ik(\omega)x_j}
```

其中：

```math
k(\omega)=\frac{\omega}{v}
```

若每個局部耦合近似正比於 \(C_c^{(j)}\)：

```math
g_\mathrm{eff}(\omega)\propto
\sum_j C_c^{(j)}e^{ik(\omega)x_j}
```

且：

```math
J(\omega)\propto
\left|
\sum_j C_c^{(j)}e^{ik(\omega)x_j}
\right|^2
```

所需量：

| 物理量 | 符號 | 來源 | 狀態 |
|---|---:|---|---|
| 耦合點數量 | \(N\) | Layout concept | TBD |
| 耦合點位置 | \(x_j\) | Layout | TBD |
| 各點局部電容 | \(C_c^{(j)}\) | Q3D / EM extraction | TBD |
| feedline phase velocity | \(v\) | EM / cross-section model | TBD |
| qubit frequency | \(\omega_q\) | Design target / model | TBD |
| 耦合點之間的 phase delay | \(k(\omega_q)(x_j-x_i)\) | Derived | TBD |
| effective coupling | \(g_\mathrm{eff}(\omega)\) | Derived | TBD |
| spectral density | \(J(\omega)\) | Derived | TBD |
| radiative decay rate | \(\Gamma_1\) | Derived | TBD |

## 5. Q3D / 靜電萃取需求

對每個耦合點，萃取需求應將局部靜電量與電路詮釋分開。

### 5.1 需萃取的電容量

| 物理量 | 說明 | 是否必要 |
|---|---|---|
| \(C_\Sigma\) | qubit island 的總電容 | 是 |
| \(C_c^{(j)}\) | 第 \(j\) 個點的局部 qubit-to-feedline coupling capacitance | 是 |
| \(C_{qq}\) | qubit self-capacitance matrix entry | 是 |
| \(C_{qf}^{(j)}\) | 第 \(j\) 個點的 qubit-feedline mutual capacitance | 是 |
| \(C_{ff}\) | 萃取視窗內 local feedline conductor self-capacitance | 選填 |
| 對地電容項 | 對局部 ground structures 的電容 | 建議 |
| 多點 cross-capacitance | 不同 coupling pads / feedline sections 之間的互電容 | 視設計而定 |

### 5.2 萃取備註

- 局部 \(C_c^{(j)}\) 主要是幾何決定的靜電參數。
- Q3D 使用的局部 feedline segment length 應被記錄。
- 在尚未選定 microwave-mode model 前，萃取出的 \(C_c^{(j)}\) 不應直接解讀為最終的 \(g\)。
- 若是離散 resonator，\(C_c^{(j)}\) 必須投影到 resonator mode normalization。
- 若是 open feedline，\(C_c^{(j)}\) 應轉換或映射到 \(g(\omega)\)、\(J(\omega)\)，或 \(\Gamma_1\)。
- 若是 giant atom，應分別萃取每個 \(C_c^{(j)}\)，並記錄其相對位置 \(x_j\) 以便計算相位因子。

### 5.3 建議輸出格式

可使用下列表格或對應 JSON/YAML 格式記錄公開或 synthetic 的萃取結果。

| coupling_point | \(x_j\) | \(C_c^{(j)}\) | \(C_\Sigma\) | extraction_window | public_note |
|---|---:|---:|---:|---|---|
| `cp1` | TBD | TBD | TBD | TBD | synthetic / public-cleared |
| `cp2` | TBD | TBD | TBD | TBD | synthetic / public-cleared |

## 6. 建議計算流程

本流程用於將幾何與靜電萃取結果轉換為 coupling model 的設計量。

1. 確認 qubit 類型與是否可使用 transmon 近似。
2. 從 Q3D 或 circuit model 取得 \(C_\Sigma\)。
3. 使用 \(C_\Sigma\) 估算 \(E_C\)。
4. 根據 junction design 或目標 \(f_{01}\) 估算 \(E_J\)。
5. 計算或數值求得 \(n_{01}\)。
6. 針對每個 coupling point 萃取 \(C_c^{(j)}\)。
7. 判斷 microwave structure 是 discrete resonator、open feedline，或 giant atom multi-point feedline。
8. 若為 discrete resonator，使用 mode-normalized \(V_{r,\mathrm{zpf}}\) 計算 \(g_r\)。
9. 若為 open feedline，使用 \(Z_0\)、\(v\)、\(c\) 將局部 \(C_c\) 映射到 \(g(\omega)\)、\(J(\omega)\) 或 \(\Gamma_1\)。
10. 若為 giant atom，加入相位因子 \(e^{ik(\omega)x_j}\)，計算 \(g_\mathrm{eff}(\omega)\) 與 \(J(\omega)\)。
11. 所有真實 tapeout-sensitive 數值應留在私有通道；公開 repo 僅保留 synthetic 或已核准公開版本。

## 7. Open simulation questions

- 哪些 simulation results 可以公開？
- 是否需要建立 synthetic example plots？
- 是否需要提供 Q3D project setup 的公開截圖或 simplified diagram？
- 哪些 model assumptions 必須留在私有通道？
- 是否需要為 `single_mode`、`continuum` 與 `giant_atom` 各準備一組 synthetic reference case？

本文件作為 `03_simulation_notes.md` 使用。
