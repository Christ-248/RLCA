**Codes A00-A21 are defined in Appendix A_actant_register.xlsx. W1 uses fossil fraction 0.45; W2 uses 0.415. Reference numbers [25] and [49], and other bracketed citations, use the revised manuscript bibliography.**

**Units: all inventory components, net results, G, magnitude thresholds, epsilon_G and omission sums are kg CO2e/t unless stated otherwise. theta_fraction and epsilon are fractions, not percentages; 0.01 means 1%. Counts are aggregate process records, not distinct actants. lambda is dimensionless.**

**Threshold files: world identifies W1/W2; capital_K is 0 for disabled A02 override and 1 for corrected override; G_kg_CO2e_per_t is fixed within that scenario; threshold_kg_CO2e_per_t = theta_fraction*G; net_gwp_full_precision is signed retained sum; net_gwp_2dp is rounded only for display; retained_records counts seed plus retained non-seed records; capital_retained_only_by_override is 1 only when K=1 and capital fails the magnitude test.**

**Table 6: archived_net and archived_retained_records reproduce the supplied no-capital-override result. corrected_net and corrected_retained_records apply A02. difference is corrected minus archived. Only five affected combinations are included. Full column names append the kg_CO2e_per_t unit.**

**Omission diagnostic: excluded_absolute_sum = 3+1.06+2; probe_absolute_sum = abs(0.40)+abs(-0.20)+abs(0.30); combined_if_disjoint is their conditional sum. Eq7_status_if_disjoint compares that sum with epsilon_G. conditional_lambda_epsilon_G is an expression only. verified_omission_bound and capture_fraction are text statuses, not numeric zeros.**

**Probe logs: seq is historical sequence; excluded_process and probe_target are archived labels; ledger_ref is an unresolved historical locator; subtree_estimate is signed kg CO2e/t; basis is the original declared estimate description. Added inventory_status, scope_sign_overlap and ledger_reference_status prevent an implication of completed screening or confirmed mapping.**

**Provenance: parameter names the input; kind TV is an inherited source-traceability label, not new verification; DECL denotes a declared assumption; tag and locator are historical references; note supplies interpretation; verification_scope states that original source claims have not been independently recertified here.**

**Calculation records: fossil_CO2, direct_CH4_N2O, consumables, capital, electricity_credit, heat_credit and metals_credit are signed contributions. net_full_precision is their sum and net_2dp is its rounded display. Conventional baseline rows gross_emissions and total_offsets are subtotals and must not be added again to their components.**

**Figure 7: perturbation states the tested range; baseline is the unperturbed scenario net; lower/upper_full_precision are ordered signed endpoint values, not parameter directions; lower/upper_2dp are display labels. All variations are one-at-a-time. APC is hypothetical. The ranges are deterministic, not probability intervals.**

**Status files: not established means evidence is unavailable or unresolved, not zero. arithmetic_matches_2dp checks only numerical agreement. No reliability statistic is asserted. Full candidate-and-probe closure remains unestablished.**

**calculation_inputs.json mirrors declared workbook inputs. fossil_W1 and direct_nonCO2 are characterized kg CO2e/t; fractions are dimensionless; electricity_MWh and throughput_t are annual quantities; electricity_factor is kg CO2e/MWh; ferrous_kg/nonferrous_kg are recovered kg/t; ferrous_factor/nonferrous_factor are illustrative kg CO2e/kg; heat and conventional_metals are signed credits; stack_total is alternative kg CO2/t; small1-3 are unresolved absolute magnitudes; probe_* are signed estimates.**

**Excel sheets retain their visible headers and units. In Table6 and Fig7, displayed precision is two decimals; calculations retain full precision. The workbook is a reconstruction and does not perform a physical inventory matrix solution.**
