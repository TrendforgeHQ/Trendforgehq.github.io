---
title: "Microsoft Reveals AI‑Driven Supply‑Chain Attack Using ARTEX Framework"
description: "Microsoft’s latest analysis shows how a China‑linked actor used the ARTEX agentic framework to breach update services, distribute credential‑stealing malware, and rapidly adapt attacks across hundreds of organizations."
slug: "microsoft-reveals-ai-driven-supply-chain-attack-using-artex-framework"
category: "Technology"
author: "Tejendra Pal Singh"
publishedAt: "2026-12-14T23:58:50.004Z"
image: "/Trendforge/images/articles/microsoft-reveals-ai-driven-supply-chain-attack-using-artex-framework.1024x576.png"
imageAlt: "Editorial image for Microsoft Reveals AI‑Driven Supply‑Chain Attack Using ARTEX Framework"
imageSource: "Cloudflare Workers AI — FLUX.1 Schnell"
imageLicense: "Model-generated"
imageGeneratedBy: "Cloudflare FLUX.1 Schnell"
---

## How the Attack Unfolded
In early December 2026, Microsoft’s Threat Intelligence team documented a supply‑chain compromise that delivered credential‑stealing malware to endpoints in many organizations. The attackers used an agentic offensive framework (AOF) known as ARTEX, a Go‑based tool that had been made closed‑source after abuse against South Korean financial institutions.

The operation began by breaching the hosting service that powers the company’s update channel.Once compromised, the actors pushed a rapidly adaptive series of malicious updates to harvest and exfiltrate credentials from affected devices. Each update installed a small executable and a set of VBScript files into the all‑users Startup folder (C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup). When a user signed in, Explorer launched the executable, which in turn ran the VBScript files with wscript.exe. The scripts harvested credentials from the device and exfiltrated them to the attackers.

Because the updates were delivered through the legitimate update infrastructure, they bypassed many traditional controls and allowed the attackers to spread quickly. The ARTEX framework enabled the actors to scan, test, and exploit internet‑facing applications at machine speed. Microsoft’s analysis notes that this capability compresses the time defenders have to investigate and contain an intrusion, while allowing attackers to pursue multiple targets and adjust their methods after failures.

## Why ARTEX Matters
Microsoft’s investigation identifies that the ARTEX framework has survived beyond its removal from GitHub in October 2026.

The use of ARTEX in this campaign illustrates a broader trend: attacker‑controlled agents can automate scanning, credential spraying, OAuth abuse, and privilege escalation. The framework’s ability to operate around the clock, on weekends and holidays, and to pursue multiple breach paths simultaneously significantly shortens the window from target selection to objective completion.

## Defensive Guidance
Microsoft has shared its findings to help defenders recognize similar patterns and hunt for related activity. The company recommends monitoring for anomalous executable and VBScript deployments in the Startup folder, as well as for rapid credential‑collection behaviors.

To aid investigation and response, Microsoft introduced Microsoft Perception, a multi‑agent security system that coordinates specialized agents through playbooks. Perception is designed to help defenders assess exposure to ARTEX‑driven attacks, accelerate detection, and prioritize remediation while keeping humans in control.

Defenders should also examine the software distribution path, the affected endpoints, and any authentication material that may have been accessible. Advanced hunting queries, Microsoft Defender detections, and indicators of compromise are available to support this effort.

## What’s Still Uncertain
While the investigation confirms the presence of ARTEX, it does not prove that the framework directed every step of the operation.Iterative scripts and naming patterns alone do not prove that an agentic framework directed the operation. Subsequent investigations must separately determine the extent of AI guidance.

Additionally, the exact extent to which the actors used ARTEX to automate password spraying, OAuth abuse, and privilege escalation remains to be fully mapped. The framework’s persistence across forks and closed‑source variants complicates attribution and limits the ability to trace the operation to a single threat actor.

## Takeaway for Defenders
Microsoft’s analysis underscores the need for visibility into update channels and startup‑folder activity. By monitoring these vectors and leveraging automated playbooks like Microsoft Perception, defenders can shorten the reaction window and reduce the impact of agentic frameworks.

What the Evidence Shows: The attack leveraged ARTEX to breach an update channel, distribute credential‑stealing malware, and adapt quickly across hundreds of endpoints. The framework’s persistence and machine‑speed capabilities compress defender response time, highlighting the importance of monitoring startup vectors and adopting automated playbooks for rapid detection and containment.


## Sources

- [Agentic offensive framework used in software supply chain attack affecting hundreds - Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)
- [China-Linked Hackers Use ARTEX AI Agents in ConnectWise Supply Chain Attack - The Hacker News](https://thehackernews.com/2026/10/china-linked-hackers-use-artex-ai.html)

