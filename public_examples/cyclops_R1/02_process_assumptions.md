# Cyclops R1 製程與幾何假設

## 1. 文件目的

本文件整理 `cyclops_R1` 的製程、材料、cross-section、幾何與邊界條件假設。

## 2. 製程假設

| 項目 | 假設 | 備註 |
|---|---|---|
| Process family | mini-foundry workflow |  |
| Substrate | TBD |  |
| Superconducting film | TBD |  |
| Dielectric environment | TBD |  |
| Ground plane style | TBD | CPW / microstrip / other / TBD |
| Junction process | TBD |  |
| Packaging / dicing | TBD |  |

## 3. Layer 與 design-rule 邊界

| 項目 | 狀態 | 備註 |
|---|---|---|
| Public layer labels | TBD |  |
| Mask-ready layer map | TBD |  |
| Minimum linewidth / gap | TBD |  |
| Alignment / overlay assumptions | TBD |  |
| Process bias assumptions | TBD |  |

## 4. Feedline / waveguide cross-section 假設

下列參數會影響 open-feedline 與 giant-atom coupling 的詮釋。

| 項目 | 符號 | 數值 | 備註 |
|---|---:|---:|---|
| transmission-line type | - | CPW / microstrip / other / TBD |  |
| characteristic impedance | \(Z_0\) | TBD |  |
| phase velocity | \(v\) | TBD |  |
| effective dielectric constant | \(\epsilon_\mathrm{eff}\) | TBD |  |
| capacitance per unit length | \(c\) | TBD |  |
| inductance per unit length | \(\ell\) | TBD |  |
| boundary condition | - | open feedline / finite resonator / TBD | 會影響 coupling model |

## 5. Qubit 幾何假設

| 項目 | 假設 | 備註 |
|---|---|---|
| qubit capacitor style | TBD |  |
| island / pad count | TBD |  |
| junction style | TBD |  |
| SQUID loop | TBD |  |
| shunt / filter / coupler | TBD |  |
| estimated \(C_\Sigma\) | TBD |  |

## 6. Coupling geometry 假設

| 耦合點 | 標籤 | 位置 \(x_j\) | 估計 \(C_c^{(j)}\) | 備註 |
|---:|---|---:|---:|---|
| 1 | `cp1` | TBD | TBD |  |
| 2 | `cp2` | TBD | TBD | Optional |
| 3 | `cp3` | TBD | TBD | Optional |
| 4 | `cp4` | TBD | TBD | Optional |

## 7. 多點耦合相位條件

若此設計為 giant atom，應記錄各耦合點之間的相位條件。

| 項目 | 符號 | 數值 | 備註 |
|---|---:|---:|---|
| 耦合點間距 | \(d_{ij}=x_j-x_i\) | TBD |  |
| qubit 頻率下波數 | \(k(\omega_q)\) | TBD | Derived |
| qubit 頻率下相位差 | \(k(\omega_q)d_{ij}\) | TBD | Derived |
| 預期干涉條件 | - | constructive / destructive / engineered |  |

## 8. Baseline parameters

此表可放置文件、範例計算或討論使用的 baseline values。

| 參數 | 符號 | 數值 | 備註 |
|---|---:|---:|---|
| qubit frequency | \(\omega_q/2\pi\) | TBD |  |
| qubit anharmonicity | \(\alpha/2\pi\) | TBD |  |
| \(E_J/E_C\) | \(E_J/E_C\) | TBD |  |
| feedline impedance | \(Z_0\) | TBD |  |
| target coupling model | - | single_mode / continuum / giant_atom / TBD |  |
| target interference condition | \(k(\omega_q)d\) | TBD | giant atom only |

## 9. Open items

- 確認製程假設的來源。
- 確認是否需要引用 design-rule reference。
- 決定 baseline values 的設定方式。

本文件作為 `02_process_assumptions.md` 使用。
