# Data dictionary

Coordinates and travel use metres, time uses seconds and speed in m/s unless the column names indicate otherwise. A tick is an abstract controller time unit. Voltage entries use V or mV as labelled. Relative discrepancies use the reference reading as denominator. Empty numerical cells denote unavailable or undefined values. A binary 1 denotes true. Input words preserve leading zeros. Q is a controller state; R is reset, S accepted Stop, I initialized, F detected fault, A candidate Start, B voltage qualification, W wheel qualification, C command qualification. A grant is a rising commanded edge. A hold preserves a previously enabled output. Exposed scenarios satisfy the qualifying premise for the tested property. A history cell contains histories yielding identical modeled observations. Distances to the next edge depend on phase. Absolute time offsets and scenario parameters refer only to the individual synthetic trace.

**control/outputs/S2_guard.csv** (8 rows) — “B”, “W”, “C”, “next_state”, “enable_edge”.

**control/outputs/S3_vectors.csv** (14 rows) — “key”, “0”, “1”, “2”, “3”, “4”, “5”, “6”, “words”.

**control/outputs/S4_lookup.csv** (32 rows) — “RSIFA/BWC”, “000”, “001”, “010”, “011”, “100”, “101”, “110”, “111”.

**control/outputs/S5_counts.csv** (7 rows) — “from/to”, “0”, “1”, “2”, “3”, “4”, “5”, “6”.

**control/outputs/S6_paths.csv** (7 rows) — “target”, “steps”, “input_words_in_order”.

**control/outputs/assignments.csv** (1792 rows) — “pre_state”, “R”, “S”, “I”, “F”, “A”, “B”, “W”, “C”, “post_state”, “command_on”, “new_enable”.

**control/outputs/comparisons.csv** (12 rows) — “source”, “artifact”, “rows_compared”, “result”.

**control/outputs/enable_edges.csv** (8 rows) — “pre_state”, “R”, “S”, “I”, “F”, “A”, “B”, “W”, “C”, “post_state”, “command_on”, “new_enable”.

**control/outputs/fault_scenarios.csv** (15 rows) — “id”, “scenario”, “initial_state”, “physical_or_interface_assumption”, “grid_cases”, “exposed_cases”, “counterexamples_in_exposure”, “finding”, “witness_parameters”, “available_observations”, “final_RSIFABWC”, “final_Q”, “predicted_response”, “property”, “residual_risk”.

**control/outputs/fault_search_grid.csv** (138 rows) — “id”, “candidate”, “parameters”, “scenario_exposed”, “property_violated”, “observation”, “response”.

**control/outputs/fault_witness_steps.csv** (70 rows) — “id”, “step”, “event”, “from_tick”, “decision_tick”, “pre_Q”, “post_Q”, “powered”, “RSIFABWC”, “grant”, “post_session”, “post_used”, “frame_json”, “physical_history”.

**control/outputs/qualitative_fmea.csv** (15 rows) — “id”, “failure_or_challenge”, “exposure_condition”, “detection_in_model”, “decision_effect_in_selected_trace”, “remaining_exposure”.

**control/outputs/stronger_claim_witnesses.csv** (2 rows) — “false_claim”, “steps”, “words_from_Q0”, “last_pre_Q”, “last_word”, “last_post_Q”.

**control/outputs/summary.csv** (15 rows) — “metric”, “value”.

**control/outputs/timed_endpoints.csv** (6400 rows) — “voltage_age”, “wheel_evaluation_age”, “command_age”, “already_used”, “current_session”, “authorized_origin”, “integrity_ok”, “start_operation”, “reported_mV”, “B”, “W”, “C”, “post_state”.

**control/outputs/timed_exploration.csv** (5 rows) — “depth”, “alphabet”, “source_states”, “checked_transitions”, “terminal_states”, “event_strings”, “grants_on_last_frame”.

**evidence/inputs/historical_aggregates.csv** (11 rows) — “key”, “value”, “unit”, “source_locator”.

**evidence/inputs/speed.csv** (9 rows) — “source_locator”, “reference_kmh”, “reading_kmh”, “archived_abs_difference_kmh”, “archived_percent”.

**evidence/inputs/timing.csv** (50 rows) — “source_locator”, “trial”, “reported_command_to_click_ms”.

**evidence/inputs/voltage.csv** (8 rows) — “source_locator”, “reference_V”, “reading_V”, “archived_abs_difference_V”, “archived_percent”.

**evidence/outputs/source_checks.csv** (9 rows) — “cross_check”, “records_checked”, “result”.

**evidence/outputs/speed_checks.csv** (9 rows) — “source_locator”, “reference_kmh”, “reading_kmh”, “signed_error_kmh”, “absolute_error_kmh”, “signed_percent”, “absolute_percent”, “nominal_voltage_guard”, “reference_voltage_guard”.

**evidence/outputs/summary.csv** (18 rows) — “metric”, “value”, “unit”.

**evidence/outputs/voltage_checks.csv** (8 rows) — “source_locator”, “reference_V”, “reading_V”, “signed_error_V”, “absolute_error_V”, “signed_percent”, “absolute_percent”, “nominal_voltage_guard”, “reference_voltage_guard”.

**evidence/outputs/voltage_decisions.csv** (38 rows) — “divider”, “case”, “status”, “age_s”, “indication_V”, “decision_lower_V”, “pass”.

**evidence/outputs/voltage_sensitivity.csv** (648 rows) — “divider”, “top_kohm”, “bottom_kohm”, “adc_pin_span_V”, “bits”, “tolerance_each”, “offset_pack_V”, “drift_pack_V_per_degC”, “delta_temperature_degC”, “downward_rate_V_per_s”, “age_s”, “max_gain”, “quantization_pack_V”, “thermal_pack_V”, “drop_after_sample_V”, “min_indicated_voltage_V”, “margin_above_42_V”.

**terminal_bound/outputs/envelope.csv** (640 rows) — “tyre_scenario”, “nominal_circumference_m”, “magnets”, “silent_s”, “acceleration_cap_m_s2”, “upper_speed_m_s”, “threshold_m_s”, “strict_margin_passes”.

**terminal_bound/outputs/optimization_check.csv** (24 rows) — “side”, “T_s”, “A_m_s2”, “mesh_intervals”, “analytic_m_s”, “lp_m_s”, “analytic_minus_lp_m_s”.

**theory/csv/histories.csv** (240 rows) — “model”, “history”, “cell”, “motion”, “report_mV”, “overread_mV”, “true_mV”, “command_age_s”, “endpoint_m_s”, “hall”, “speed_band”, “pack_ok”, “motion_ok”, “request_ok”, “safe”, “nominal”.

**theory/csv/history_cells.csv** (60 rows) — “model”, “cell”, “histories”, “safe”, “unsafe”, “greatest”, “nominal”, “safe_witness”, “unsafe_witness”.

**theory/csv/policy_summary.csv** (4 rows) — “model”, “histories”, “cells”, “possible_rules”, “sound_rules”, “greatest_grant_cells”, “mixed_cells”, “nominal_cells”, “nominal_unsafe_cells”.

**theory/csv/published_wheel_checks.csv** (39 rows) — “table”, “radius_m”, “acceleration_m_s2”, “quantity”, “computed”, “printed”.

**theory/csv/qualification_boundaries.csv** (135 rows) — “status”, “form”, “age_ticks”, “stimulus_mV”, “expected”, “actual”.

**theory/csv/timing_transcription_check.csv** (1 rows) — “count”, “mean_ms”, “min_ms”, “max_ms”, “sample_sd_ms”, “population_sd_ms”, “historical_sd_ms”.

**wheel/data/decisions.csv** (1024 rows) — “tyre”, “scenario”, “decision_s”, “window_s”, “signed_v_m_s”, “status”, “unsafe_silent”.

**wheel/data/envelope.csv** (8400 rows) — “tyre”, “C_scale”, “C_m”, “N”, “pitch_m”, “phase_remaining_fraction”, “remaining_m”, “initial_speed_kmh”, “a_m_s2”, “first_edge_s”, “edge_speed_m_s”, “at_or_above_s”, “strictly_above_s”.

**wheel/data/events.csv** (74 rows) — “tyre”, “scenario”, “physical_ordinal”, “time_s”, “lattice_index”, “approach_sign”, “disposition”.

**wheel/data/figure_envelope_curves.csv** (1080 rows) — “tyre”, “panel”, “input_value”, “delay_s”.

**wheel/data/geometry.csv** (2 rows) — “tyre”, “rim_in”, “width_in”, “nominal_C_m”, “N”, “pitch_m”, “criterion_kmh”, “worst_cruise_s”, “rest_a_m_s2”, “rest_first_s”, “rest_exposure_s”, “rest_peak_exposure_a_m_s2”, “rest_peak_exposure_s”.

**wheel/data/legs.csv** (70 rows) — “tyre”, “scenario”, “leg”, “start_s”, “duration_s”, “initial_x_m”, “initial_v_m_s”, “a_m_s2”.

**wheel/data/miss_bounds.csv** (72 rows) — “tyre”, “N”, “pitch_m”, “phase_remaining_fraction”, “consecutive_misses”, “speed_kmh”, “next_observed_s”, “all_phase_bound_s”.

**wheel/data/onset_windows.csv** (204 rows) — “tyre”, “window_s”, “onset_s”, “motion_age_s”, “phase_remaining_fraction”, “a_m_s2”, “first_edge_s”, “decision_v_m_s”, “silent”, “unsafe_silent”.

**wheel/data/scenarios.csv** (32 rows) — “tyre”, “scenario”, “N”, “C_m”, “horizon_s”, “channel_mode”, “diagnosis”, “miss_ordinals”, “gap_start_s”, “gap_end_s”, “physical_count”, “accepted_count”, “first_physical_s”, “first_accepted_s”, “exposure_end_s”, “at_or_above_s”, “strictly_above_s”.

**wheel/data/traces.csv** (7712 rows) — “tyre”, “scenario”, “time_s”, “x_m”, “signed_v_m_s”.

**wheel/data/variable_bounds.csv** (108 rows) — “tyre”, “N”, “pitch_m”, “phase_remaining_fraction”, “v0_m_s”, “switch_s”, “first_a_m_s2”, “final_a_m_s2”, “earliest_s”, “numerical_first_s”, “latest_s”, “actual_exposure_s”.
