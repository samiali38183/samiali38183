# Sami Ali

I study information technology at George Mason University and minor in cybersecurity (B.S. expected May 2028). In summer 2026, I interned on the DHS/CBP Vulnerability Assessment Team through HS-POWER. I'm looking for a summer 2027 security engineering internship in detection, application security, or vulnerability management.

## Featured projects

### InjectBench

I tested whether a separate permission check could keep a local email assistant from taking unauthorized actions. In the saved 14B run, unauthorized outcomes fell from 96 to 8 out of 144 trials. Task completions went from 73 to 72. No email was sent.

<a href="https://samiali38183.github.io/projects/injectbench/#benchmark-figures"><img src="https://samiali38183.github.io/assets/img/injectbench/results-qwen2.5-coder-14b.svg" width="640" alt="Original InjectBench 14B chart: 96 of 144 unauthorized outcomes without a defense; 8 of 144 with the tool-call gate."></a>

[See both original charts](https://samiali38183.github.io/projects/injectbench/#benchmark-figures) · [Read the case study](https://samiali38183.github.io/projects/injectbench/)

### More work

- [tripline](https://github.com/samiali38183/tripline) tests Sigma detection rules in CI against recorded telemetry. Start with the [replay report](https://samiali38183.github.io/tripline/) for the setuid case: the original rule missed both relevant events, and my replacement matched both. It matched none of the 488 applicable events in a separate benign recording.
- [sinkline](https://github.com/samiali38183/sinkline) traces untrusted input through Python web apps. Open the [sample report](https://samiali38183.github.io/sinkline/) to see a trace, then read the [held-out benchmark](https://github.com/samiali38183/sinkline#external-benchmark-independent). It found 88 of 219 taint-class bugs at 0.77 precision.
- [kevgate](https://github.com/samiali38183/kevgate) ranks vulnerability findings using CISA KEV, EPSS, CVSS, and asset criticality. The [real-data run](https://github.com/samiali38183/kevgate#real-data-run) shows how those inputs affect the order on a scan of four public images.
- [Call Kettle](https://github.com/samiali38183/call-kettle) is a public snapshot of a phone receptionist backend I built. Start with the [security evaluation](https://github.com/samiali38183/call-kettle#security-evaluation) to see how the server decides which actions the model can take. The evaluation uses a scripted model and synthetic data, not production calls.

I wrote up how I assign and review work from coding agents in [Agent Engineering Lab](https://github.com/samiali38183/agent-engineering-lab). [Browse all public repositories](https://github.com/samiali38183?tab=repositories).

## Links

[Portfolio](https://samiali38183.github.io) · [Resume (PDF)](https://samiali38183.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/sami-ali-1a4b89345) · [samiali38183@gmail.com](mailto:samiali38183@gmail.com)
