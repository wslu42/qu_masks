# Cyclops R1 公開設計需求收集表

## 1. 文件目的

本文件是 `cyclops_R1` 專案資料夾的公開版 design-intake template。

它用來收集非機密資訊，協助對齊 transmon 類型 qubit 與微波傳輸結構之間的耦合模型，包括單點 feedline coupling，以及 giant-atom 風格的多點耦合。

請勿在此公開文件中放入客戶機密 layout、GDS/OAS 資料、mask data、專有電路尺寸、未公開效能目標，或任何受 NDA 約束的資訊。若不確定某項資訊是否可公開，請預設留在核准的私有通道中。

## 2. 專案識別資訊

| 欄位 | 公開填寫內容 |
|---|---|
| 專案代號 | Cyclops R1 |
| 專案類型 | 超導電路耦合測試載具 |
| 公開描述 | Transmon 類型人工原子耦合至微波傳輸結構 |
| 機密客戶名稱 | 不得放入公開 repo |
| 私有溝通通道 | 使用核准的私有通道 |
| 公開資料夾 | `cyclops_R1/` |
| 文件負責人 | TBD |
| 最後更新 | TBD |

## 3. 元件概念

請使用去識別化語言描述設計概念。

| 問題 | 公開回答 |
|---|---|
| qubit 是 transmon-like、fluxonium-like，或其他類型？ | TBD |
| 微波結構是離散 resonator、open feedline，或其他形式？ | TBD |
| 元件預期是 point-like atom 還是 giant atom？ | TBD |
| 對同一條 feedline 的耦合點數量 | TBD |
| 預期耦合機制 | 電容式 / 電感式 / 混合式 / TBD |
| 元件用途是 readout、relaxation engineering、干涉控制，或其他功能？ | TBD |

## 4. Transmon 參數收集

在計算 qubit-resonator 或 qubit-feedline coupling 前，需先確認 transmon 本身的基礎參數。公式、近似式與 numerical diagonalization 建議放在 `03_simulation_notes.md`。

| 項目 | 數值 | 公開備註 |
|---|---:|---|
| 估計 \(C_\Sigma\) | TBD | 僅限 synthetic 或已核准公開 |
| 估計 \(E_C/h\) | TBD | 僅限 synthetic 或已核准公開 |
| 估計 \(E_J/h\) | TBD | 僅限 synthetic 或已核准公開 |
| 估計 \(E_J/E_C\) | TBD | Derived |
| 估計 \(f_{01}=\omega_{01}/2\pi\) | TBD | Derived / target |
| 估計 \(\alpha/2\pi\) | TBD | Derived / target |
| 估計 \(n_{01}\) | TBD | Derived 或 numerical |
| 是否使用 numerical diagonalization | TBD | Yes / No / TBD |

## 5. 耦合模型選擇

請選擇預期使用的建模 regime。此處只記錄 design-intake 層級的選擇；詳細公式、模型假設與詮釋流程放在 `03_simulation_notes.md`。

| 模型 | 何時使用 | 公開狀態 |
|---|---|---|
| `single_mode` | 微波結構可視為離散 resonator mode | TBD |
| `continuum` | 微波結構是 open feedline 或 continuum bath | TBD |
| `giant_atom` | 同一 qubit 透過多個空間分離點耦合到同一 feedline | TBD |
| `other` | 需要其他 microwave environment model | TBD |

## 6. 幾何資訊收集

本公開文件中只能提供已核准公開或 synthetic 的數值。與製程、cross-section、layer、材料、邊界條件相關的公開假設，請整理到 `02_process_assumptions.md`。

### 6.1 Qubit 幾何

| 項目 | 數值 | 公開備註 |
|---|---:|---|
| qubit capacitor style | TBD | 僅使用通用描述 |
| junction style | TBD | 不放入專有 junction 細節 |
| island / pad 數量與通用描述 | TBD | 僅使用去識別化描述 |
| 估計 \(C_\Sigma\) | TBD | 僅限 synthetic 或已核准公開 |
| 是否含 SQUID loop | TBD | 若敏感則留在私有通道 |
| 是否含額外 shunt / filter / coupler | TBD | 僅公開通用描述 |

### 6.2 Feedline / waveguide 幾何

| 項目 | 數值 | 公開備註 |
|---|---:|---|
| transmission-line type | CPW / microstrip / other / TBD | 僅公開描述 |
| nominal \(Z_0\) | TBD | 僅限 synthetic 或已核准公開 |
| phase velocity \(v\) | TBD | 僅限 synthetic 或已核准公開 |
| boundary condition | Open feedline / finite resonator / TBD | 會影響耦合模型選擇 |
| feedline 是否用於 multiplexed readout | TBD | 僅公開通用描述 |

### 6.3 耦合幾何

| 耦合點 | 公開標籤 | 位置 \(x_j\) | 估計 \(C_c^{(j)}\) | 備註 |
|---:|---|---:|---:|---|
| 1 | `cp1` | TBD | TBD | 僅限公開或 synthetic |
| 2 | `cp2` | TBD | TBD | Optional |
| 3 | `cp3` | TBD | TBD | Optional |
| 4 | `cp4` | TBD | TBD | Optional |

## 7. 設計目標

僅使用已核准公開或 synthetic 的目標值。

| 目標 | 符號 | 數值 | 備註 |
|---|---:|---:|---|
| qubit frequency | \(\omega_q/2\pi\) | TBD | 僅限公開或 synthetic |
| qubit anharmonicity | \(\alpha/2\pi\) | TBD | 僅限公開或 synthetic |
| \(E_J/E_C\) | \(E_J/E_C\) | TBD | 僅限公開或 synthetic |
| feedline impedance | \(Z_0\) | TBD | 僅限公開或 synthetic |
| coupling model | `single_mode` / `continuum` / `giant_atom` | TBD | 選擇一項 |
| target single-mode coupling | \(g_r/2\pi\) | TBD | 僅適用於 discrete mode |
| target spectral density | \(J(\omega_q)\) | TBD | 適用於 continuum |
| target radiative decay | \(\Gamma_1\) | TBD | 適用於 continuum |
| target interference condition | \(k(\omega_q)d\) | TBD | 適用於 giant atom |
| target protected / suppressed frequency | \(\omega_\mathrm{off}\) | TBD | 若適用 |
| target enhanced coupling frequency | \(\omega_\mathrm{on}\) | TBD | 若適用 |

## 8. 開放問題

下列問題應在進入私有、tapeout-ready 設計交換前先釐清。

1. qubit 是否確定可用 transmon model？是否需要 numerical diagonalization？
2. \(C_\Sigma\)、\(E_C\)、\(E_J\)、\(E_J/E_C\)、\(\alpha\)、\(n_{01}\) 的來源分別是什麼？
3. 微波結構預期是 open feedline 還是 discrete resonator？
4. 若是 feedline，耦合應用 \(g(\omega)\)、\(J(\omega)\)，還是 \(\Gamma_1\) 指定？
5. 若是 giant atom，預期有幾個耦合點？
6. 所有耦合點是否設計為相同？
7. 在 \(\omega_q\) 下，耦合點之間的目標 phase separation 是多少？
8. 設計目標是增強 radiative coupling、抑制 radiative coupling，還是工程化一個頻率相依響應？
9. Q3D extraction 應逐一針對各耦合點執行，還是針對完整多點幾何執行？
10. 公開文件是否可使用 synthetic example numbers？
11. 哪些細節必須留在私有通道？

## 9. 公開/私有邊界檢查表

提交更新到此公開資料夾前，請確認：

- [ ] 未包含客戶名稱。
- [ ] 未包含客戶 layout 檔案。
- [ ] 未包含 GDS/OAS/mask data。
- [ ] 未包含專有製程 recipe。
- [ ] 未包含機密 layer mapping。
- [ ] 未包含未公開效能資料。
- [ ] 未包含未核准公開的 \(E_J\)、\(E_C\)、frequency、coupling、decay rate 或其他 performance target。
- [ ] 數值範例為 synthetic，或已明確核准公開。
- [ ] 任何真實、專案特定資料都已移到核准的私有通道。

## 10. 建議下一步

1. 完成此 intake 表格中的公開或 synthetic 欄位。
2. 將製程、cross-section、layer、材料、幾何邊界條件整理到 `02_process_assumptions.md`。
3. 將 Q3D extraction、模型公式與計算流程整理到 `03_simulation_notes.md`。
4. 將真實 tapeout-sensitive implementation details 留在私有通道；公開 repo 只保留 sanitized 或 synthetic 版本。

本文件作為 `01_design_intake.md` 使用。
