**Relational Life Cycle Assessment: an actor-network approach to system-boundary setting in the inventory model, applied to the carbon footprint of a contested energy-from-waste plant**

**Revision package prepared 4 December 2026 from the supplied 17 deposit files and the revised manuscript. These files have not been published to Zenodo and no new DOI or release version is asserted.**

**Scope: manuscript Appendix A, Tables 2-6 and numerical inputs/results supporting Figures 5-7. The register and Table 2 are preserved unchanged. Tables 3-5 are aligned with the supplied revised manuscript. Source reference numbers refer to that manuscript; they are not newly verified citations.**

**Functional unit: 1 tonne of residual MSW received at the facility gate. Characterized contributions and net GWP are kg CO2e/t. Positive values are burdens; negative values are credits. Direct CH4 and N2O values 0.10 and 1.70 are characterized contributions, not gas masses. Their aggregate is 1.80. Calculations retain unrounded inputs; W2 = 1.327619... rounds to 1.33.**

**Evidence limits: capital 18 and alternative metals factors 1.6 and 12.5 are illustrative inputs. Source locators are inherited from the supplied records; this package does not independently establish their underlying evidence. No case-specific allocation weights or numerical allocation are supplied.**

**calculation_workbook.xlsx retains the original sheets and repairs two circular input formulas. Added Threshold_sweep and Table6 sheets reproduce the corrected override comparison; Omission distinguishes the termination tolerance from the conditional envelope; Fig7 supplies all 32 endpoint values. All are live formulas. The workbook remains a revision-stage reconstruction, not an original study working file.**

**calculation_Steps.xlsx retains its explanatory calculation sequence, with executable arithmetic and unrounded operands. conventional_baseline.csv is unchanged because its values reconcile. calculation_records_W1_W2.csv gives unrounded components. Table5_scenario_grid.xlsx retains the numerical scenario totals and corrects the guidance/measurement labels.**

**v3_theta_sweep_W1.csv and v3_theta_sweep_W2.csv now contain corrected results with the capital override enabled. threshold_sweep_comparison.csv provides both modes for all five thresholds. capital_K is the A02 process flag (0 disabled, 1 enabled); capital_retained_only_by_override counts only capital when it fails the magnitude test. It is not the former undefined override_count. The seed is retained by definition. Other retained records exceed the tested thresholds; flags for all actants are not reconstructed.**

**table6_override_comparison.csv lists each of the five affected scenario/threshold combinations separately. W1 at 2%, 3%, 5% changes from 3.46 to 21.46; W2 at 3%, 5% changes from -30.67 to -12.67. Each adds 18 and one retained record (4 to 5). W2 at 2% is already retained by magnitude; the default 1% totals remain unchanged.**

**G is fixed within each scenario sweep and includes the magnitudes of six retained aggregate records plus three unresolved small magnitudes (3.00, 1.06, 2.00). This diagnostic reference domain is not a verified facility-gate physical inventory. The identities, signs, mappings and overlap of the small records are unresolved. No missing process identity is invented.**

**proposition1_omission_bound.csv keeps its historical filename for replacement continuity but is now a qualified diagnostic, not a validated bound. Eq. (7) compares 6.96 with epsilon*G (4.579979 and 4.409295), conditional on disjoint contributions. It fails in both worlds. lambda*epsilon*G (9.159957 and 8.818590) is only a conditional expression. Verified bound and capture fraction are not established.**

**probe_log_W1.csv and probe_log_W2.csv retain original estimates and historic identifiers. Added fields state their exclusion and unresolved scope/sign/overlap. ledger_ref is a historic locator, not an asserted current Table 3 row. Their presence does not establish a completed boundary search.**

**v1_consistency.csv is now an arithmetic check only: physical mass/energy closure is not established, no explicit matrix verification is performed, and no independent validation is claimed. v5_reliability.csv is a withdrawal/status record; the former demonstration placeholder statistics are not empirical results. v7_traceability.csv does not claim 100% traceability or procedural closure. Original files are preserved outside this upload directory for author audit.**

**Run Python 3.11 or later with scripts/reproduce.py. No third-party Python packages are needed. The script reads calculation_inputs.json and regenerates the derived CSVs plus audit_calculations.json. It was prepared for this revision. It does not regenerate Excel formatting; if inputs change, update the corresponding workbook inputs and regenerate/check both outputs. The fixed reported manuscript controls intentionally flag changes.**

**Bold denotes revised/new Excel cells and new narrative documentation. CSV, JSON and Python cannot store bold formatting without changing their machine-readable contents; CHANGELOG.md and change_log.csv identify those changes. Existing unchanged bold formatting is retained. No third-party source reports are redistributed.**

**No Supplementary Table S1, coding dataset, completed reliability analysis, preregistration or full physical frontier inventory is created or implied by this package. Figure source design files and plotting scripts are outside this package; figure7_sensitivity.csv provides the checked plotting data. No new author identity, affiliation, license, publication date or DOI is invented.**
