# Cyclops R1 公開製程與幾何假設

## 1. 文件目的

本文件整理 `cyclops_R1` 可公開分享的製程、材料、cross-section、幾何與邊界條件假設。

此處只應記錄 synthetic、公開資料，或已明確核准可公開的摘要。專有製程 recipe、完整 layer mapping、實際客戶 layout、mask-ready design rule、內部製程限制與 tapeout-sensitive implementation details 應留在核准的私有通道。

## 2. 公開層級製程假設

| 項目 | 公開假設 | 備註 |
|---|---|---|
| Process family | mini-foundry workflow | 公開描述即可 |
| Substrate | TBD | synthetic 或 public-cleared |
| Superconducting film | TBD | 僅公開通用材料類別 |
| Dielectric environment | TBD | 僅公開通用描述 |
| Ground plane style | TBD | CPW / microstrip / other / TBD |
| Junction process | TBD | 不包含專有 recipe |
| Packaging / dicing | TBD | 若敏感則留在私有通道 |

## 3. Layer 與 design-rule 邊界

| 項目 | 公開狀態 | 備註 |
|---|---|---|
| Public layer labels | TBD | 可使用 generic labels |
| Mask-ready layer map | Private | 不放入公開 repo |
| Minimum linewidth / gap | TBD | 僅限 public-cleared 或 broad public range |
| Alignment / overlay assumptions | TBD | 僅限公開摘要 |
| Etch / deposition recipe | Private | 不放入公開 repo |
| Process bias assumptions | Private / TBD | 預設留在私有通道 |

## 4. Feedline / waveguide cross-section 假設

下列參數會影響 open-feedline 與 giant-atom coupling 的詮釋。若實際 cross-section 或材料參數為機密，公開文件應使用 synthetic values 或符號化描述。

| 項目 | 符號 | 數值 | 公開備註 |
|---|---:|---:|---|
| transmission-line type | - | CPW / microstrip / other / TBD | 僅公開描述 |
| characteristic impedance | \(Z_0\) | TBD | synthetic 或 public-cleared |
| phase velocity | \(v\) | TBD | synthetic 或 public-cleared |
| effective dielectric constant | \(\epsilon_\mathrm{eff}\) | TBD | synthetic 或 public-cleared |
| capacitance per unit length | \(c\) | TBD | synthetic 或 public-cleared |
| inductance per unit length | \(\ell\) | TBD | synthetic 或 public-cleared |
| boundary condition | - | open feedline / finite resonator / TBD | 會影響 coupling model |

## 5. Qubit 幾何公開假設

| 項目 | 公開假設 | 備註 |
|---|---|---|
| qubit capacitor style | TBD | 僅使用通用描述 |
| island / pad count | TBD | 若敏感則改用 generic description |
| junction style | TBD | 不包含專有 junction details |
| SQUID loop | TBD | 若敏感則留在私有通道 |
| shunt / filter / coupler | TBD | 僅公開通用功能描述 |
| estimated \(C_\Sigma\) | TBD | synthetic 或 public-cleared |

## 6. Coupling geometry 公開假設

| 耦合點 | 公開標籤 | 位置 \(x_j\) | 估計 \(C_c^{(j)}\) | 備註 |
|---:|---|---:|---:|---|
| 1 | `cp1` | TBD | TBD | synthetic 或 public-cleared |
| 2 | `cp2` | TBD | TBD | Optional |
| 3 | `cp3` | TBD | TBD | Optional |
| 4 | `cp4` | TBD | TBD | Optional |

若實際 coupling gap、coupling length、finger geometry 或 pad geometry 為機密，公開版本應只保留符號、範例值，或去識別化描述。

## 7. 多點耦合相位條件

若此設計為 giant atom，應記錄各耦合點之間的相位條件。若實際距離或頻率為機密，請在公開文件中使用 synthetic example 或只保留符號表達。

| 項目 | 符號 | 數值 | 備註 |
|---|---:|---:|---|
| 耦合點間距 | \(d_{ij}=x_j-x_i\) | TBD | synthetic 或 public-cleared |
| qubit 頻率下波數 | \(k(\omega_q)\) | TBD | Derived |
| qubit 頻率下相位差 | \(k(\omega_q)d_{ij}\) | TBD | Derived |
| 預期干涉條件 | - | constructive / destructive / engineered | 僅公開通用描述 |

## 8. 公開 baseline parameters

此表可放置文件、範例計算或公開討論使用的 baseline values。真實 tapeout-sensitive targets 應留在私有通道。

| 參數 | 符號 | 公開值 | 備註 |
|---|---:|---:|---|
| qubit frequency | \(\omega_q/2\pi\) | TBD | synthetic 或 public-cleared |
| qubit anharmonicity | \(\alpha/2\pi\) | TBD | synthetic 或 public-cleared |
| \(E_J/E_C\) | \(E_J/E_C\) | TBD | synthetic 或 public-cleared |
| feedline impedance | \(Z_0\) | TBD | synthetic 或 public-cleared |
| target coupling model | - | single_mode / continuum / giant_atom / TBD | 公開摘要 |
| target interference condition | \(k(\omega_q)d\) | TBD | giant atom only |

## 9. 公開/私有邊界

公開版本可以包含：

- synthetic values
- generic process labels
- sanitized cross-section summaries
- broad public design-rule assumptions
- public-level coupling geometry descriptions
- symbolic expressions and non-confidential derived quantities

公開版本不應包含：

- customer GDS/OAS/mask files
- full customer-specific layout screenshots
- proprietary coupler geometry
- wafer/process recipes
- confidential layer mapping
- unpublished device performance targets
- NDA-covered customer or business information

## 10. Open items

- 確認哪些製程假設可以公開。
- 確認是否需要引用公開 design-rule reference。
- 決定 baseline values 使用 synthetic numbers 或 public-cleared values。
- 將所有 sensitive implementation details 移到核准的私有通道。

本文件作為 `02_process_assumptions.md` 使用。
