# CausalDrift

**CausalDrift: A Causal Inference-Based Predictive Drift Detection and Self-Healing Framework for Cloud-Native Architectures**
Nihar Karra · preprint · [PDF](CausalDrift_Arxiv.pdf)

## Abstract

Configuration drift in cloud-native environments is a long-standing cause of service degradation, SLA violations and cascading failures. Most drift detection is reactive: it finds a deviation only after it shows up as an anomaly. CausalDrift predicts drift before it causes failures, using structural causal models (SCMs) and interventional reasoning. It builds a dynamic causal graph of system configurations and health metrics, introduces a Causal Drift Score (CDS) for measuring drift severity, and uses counterfactual reasoning to compute the smallest remediation that fixes the drift.

## Citation

```bibtex
@misc{karra_causaldrift,
  author = {Karra, Nihar},
  title  = {CausalDrift: A Causal Inference-Based Predictive Drift Detection and Self-Healing Framework for Cloud-Native Architectures},
  note   = {Preprint},
  url    = {https://github.com/niharkarra/arxixpaper}
}
```
