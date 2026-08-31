---
layout: home

hero:
  name: Flocks
  text: Agent-Powered Security Operations
  tagline: Build repeatable workflows and closed-loop operations from everyday security work
  actions:
    - theme: brand
      text: Quick Start
      link: /en/md/quick-start-install
    - theme: alt
      text: Overview
      link: /en/md/overview
    - theme: alt
      text: Scenarios
      link: /en/md/scenarios
    - theme: alt
      text: Simplified Chinese
      link: /
    - theme: alt
      text: GitHub
      link: https://github.com/AgentFlocks/flocks

features:
  - icon: 🤖
    title: Multi-agent Collaboration
    details: Rex handles intent recognition, goal decomposition, and execution coordination, while specialist Agents focus on intelligence, host, vulnerability, and web-data tasks.
    link: /en/md/modules/agents
    linkText: Agents
  - icon: 🔁
    title: Workflow Orchestration
    details: Workflows turn scattered actions into stable, testable playbooks. Task Center supports scheduled runs, batch processing, and continuous operations.
    link: /en/md/modules/workflow
    linkText: Workflows
  - icon: 🧰
    title: Tools and MCP
    details: A unified tool system covers built-in tools, API tools, Python tools, and MCP services, bringing ThreatBook, VT, FOFA, and internal platforms into one execution context.
    link: /en/md/modules/tools
    linkText: Tools
  - icon: 📚
    title: Skills and Knowledge Reuse
    details: Skills capture procedures, policies, methodologies, and task templates so individual experience becomes shared operational knowledge.
    link: /en/md/modules/skills
    linkText: Skills
  - icon: 🔌
    title: Security Device Integration
    details: Connect security devices, APIs, web consoles, and intranet systems so external capabilities can be used directly by Flocks.
    link: /en/md/modules/devices
    linkText: Devices
  - icon: 🛡️
    title: Security Scenarios
    details: Reusable practices for alert triage, host inspection, device integration, threat intelligence, vulnerability validation, and other SOC workflows.
    link: /en/md/scenarios
    linkText: Scenarios
---

<div style="max-width: 960px; margin: 48px auto 0; padding: 0 24px;">

## Who should read this documentation

- **Security operations teams** that need multi-source correlation and initial alert triage
- **Platform operations teams** that want to turn investigation steps into Workflows, Skills, or specialist Agents
- **Integration teams** that need to connect security devices, APIs, web consoles, or intranet systems
- **Architecture and governance teams** that want to turn one-time analysis into continuously running capability

## Find What You Need

### Getting Started

1. Start with [Overview](/en/md/overview) to understand what Flocks is for.
2. Follow [Quick Start](/en/md/quick-start-install) to install the minimum environment.
3. Complete [First-Time Setup](/en/md/quick-start-first-config) for accounts and model configuration.
4. Start with one core scenario: [Alert Triage](/en/md/scenarios/alert-triage) or [Threat Intelligence](/en/md/scenarios/threat-intel).

### Deployment and Setup

1. Follow [Deployment and Configuration](/en/md/communication) in order.
2. Configure models and providers with [Model Configuration](/en/md/communication-models) and [Model Troubleshooting](/en/md/llm_models#model-error-troubleshooting).
3. Configure message channels: [DingTalk](/en/md/channels/dingtalk), [Feishu](/en/md/channels/feishu), [WeCom](/en/md/channels/wecom), [Slack](/en/md/channels/slack), [Telegram](/en/md/channels/telegram), [WeChat](/en/md/channels/weixin), [WhatsApp](/en/md/channels/whatsapp), or [Email Integration](/en/md/channels/email).
4. Connect internal tools from [Tools](/en/md/modules/tools).

### Building SOC Scenarios

1. Understand the product architecture in [Modules](/en/md/modules): Agents, Workflows, and Task Center.
2. Jump to a scenario such as [Alert Triage](/en/md/scenarios/alert-triage), [Host Inspection](/en/md/scenarios/host-forensics), or [Vulnerability Validation](/en/md/scenarios/vuln-verification).
3. Turn repeatable work into ongoing scheduled operations with [Tasks](/en/md/modules/tasks) and [Operations](/en/md/operations).
4. Use the troubleshooting pages when blocked: [Installation Troubleshooting](/en/md/operations#installation-troubleshooting) and [Upgrade Troubleshooting](/en/md/operations#handling-upgrade-exceptions).

</div>
