---
layout: post
title: "Kotlin 2.5.0 vs 2.4.21"
date: 2026-12-02
report_id: "run-46905403642-caching-attempt-1"
report_kind: "caching"
report_schema_version: "1.0.0"
report_link: /Telltale/reports/experiment_results_20261202152016.html
viewer_link: /Telltale/experiments/run-46905403642-caching-attempt-1/
json_link: /Telltale/data/experiments/run-46905403642-caching-attempt-1.json.gz
report_data: /Telltale/data/experiments/run-46905403642-caching-attempt-1.json.gz
summary: "Build mean +3.09%; Build median +4.52%; Build P90 -0.61%; Configuration mean +4.03%; Configuration median +7.61%; Configuration P90 +0.24%."
tags: ["dependencies cache"]
experiment_snapshot:
  metric: "Overall build time"
  unit: "seconds"
  variant_a:
    label: "2.4.21"
    mean: 239.693
    p50: 229.547
    p90: 295.860
  variant_b:
    label: "2.5.0"
    mean: 247.110
    p50: 239.924
    p90: 294.042
  config_metric: "Configuration time"
  config_unit: "seconds"
  config_variant_a:
    mean: 36.273
    p50: 34.824
    p90: 44.036
  config_variant_b:
    mean: 37.733
    p50: 37.475
    p90: 44.142
  summary: "Build mean +3.09%; Build median +4.52%; Build P90 -0.61%; Configuration mean +4.03%; Configuration median +7.61%; Configuration P90 +0.24%."
  insights:
    - "Build mean and P90 moved in opposite directions."
    - "Configuration median changed +7.61%."
---
[Interactive report](/Telltale/experiments/run-46905403642-caching-attempt-1/)
[Report 📊](../../reports/experiment_results_20261202152016.html)
