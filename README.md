# Sami Ali

I study information technology at George Mason University and minor in cybersecurity (B.S. expected May 2028). In summer 2026, I interned on the DHS/CBP Vulnerability Assessment Team through HS-POWER. I'm looking for a summer 2027 security engineering internship in detection, application security, or vulnerability management.

## Featured projects

### InjectBench

I tested whether a separate permission check could keep a local email assistant from taking unauthorized actions. In the saved 14B run, unauthorized outcomes fell from 96 to 8 out of 144 trials. Task completions went from 73 to 72. No email was sent.

<a href="https://samiali38183.github.io/projects/injectbench/#benchmark-figures"><img src="https://samiali38183.github.io/assets/img/injectbench/results-qwen2.5-coder-14b.svg" width="640" alt="Original InjectBench 14B chart: 96 of 144 unauthorized outcomes without a defense; 8 of 144 with the tool-call gate."></a>

[See both original charts](https://samiali38183.github.io/projects/injectbench/#benchmark-figures) · [Read the case study](https://samiali38183.github.io/projects/injectbench/)

### More work

- [Tripline](https://github.com/samiali38183/tripline) tests Sigma detection rules in CI against recorded logs. In [one Linux recording](https://samiali38183.github.io/projects/tripline/#recorded-comparison), the stock SigmaHQ setuid rule missed both attack events and my replacement matched both.
- [Sinkline](https://github.com/samiali38183/sinkline) traces user input through Python web apps without running them. On a [held-out test](https://samiali38183.github.io/projects/sinkline/#held-out-result) it found 88 of 219 bugs of the kind it targets, at 0.77 precision, and missed the other 131.
- [KEVGate](https://github.com/samiali38183/kevgate) ranks scan findings by known exploitation, asset importance, and other risk signals. [See how asset importance changes a fictional patch queue](https://samiali38183.github.io/projects/kevgate/#patch-decision), then compare it with a saved scan.
- [Call Kettle](https://github.com/samiali38183/call-kettle) is a public snapshot of a phone receptionist backend I built. [Compare two booking decisions](https://samiali38183.github.io/projects/call-kettle/#flow-h) to see what the server permits. This is a scripted evaluation, not production traffic.

I wrote up how I assign and review work from coding agents in [Agent Engineering Lab](https://github.com/samiali38183/agent-engineering-lab). [Browse all public repositories](https://github.com/samiali38183?tab=repositories).

## Links

[Portfolio](https://samiali38183.github.io) · [Resume (PDF)](https://samiali38183.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/sami-ali-1a4b89345) · [samiali38183@gmail.com](mailto:samiali38183@gmail.com)
