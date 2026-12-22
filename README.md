FusionOS
========

**One desktop. Many AI models. One unified workflow.**

FusionOS is an early-stage Linux-based operating system venture exploring a better way to work with artificial intelligence. Our vision is a desktop where conversational AI, productivity tools, intelligent automation and coding agents are available directly from the operating system rather than scattered across separate applications.

The vision
----------

- **AI workspace:** a unified interface for GPT-style assistants and multiple model providers, with clear controls over data and model selection.
- **Developer Mode:** a dedicated workspace for coding agents, repositories, terminals, project context and human-approved code changes.
- **Everyday productivity:** documents, spreadsheets, files and browser tools connected through a consistent desktop experience.
- **Privacy and flexibility:** support for local models where hardware permits, with transparent permissions for cloud providers.

These AI orchestration capabilities are product goals, not shipped integrations.

Current prototype — v0.6
------------------------

| Component | Current stage |
| --- | --- |
| Interactive desktop | Working browser-based prototype with independent windows, file tools, productivity apps, themes and bundled app launcher |
| Native Linux preview | Bootable experimental Linux VM with graphical sign-in, local applications and persistent storage |
| Wayland | Experimental compositor with two independent clients; general client compatibility is not implemented |
| AI assistant | Optional local model interface; requires separately running compatible service |
| Native internet | DHCP and local HTTP tested in QEMU; external DNS remains unresolved |
| Physical hardware | Not validated; Mac launcher has not been run on macOS |

**Browser prototype — multitasking with Writer and Sheets** (illustrative workspace content)

![FusionOS 0.6 interactive desktop](screenshots/FusionOS-0.6-Preview.png)

**Native Linux VM — experimental Wayland clients**

![FusionOS 0.6 Wayland lab](screenshots/FusionOS-0.6-Wayland.png)

The web prototype and Linux VM are separate builds. FusionOS is not a production-ready operating system, and no third-party model partnerships or application compatibility claims are made.

Technical direction
-------------------

The next milestone is to unify the browser prototype's interaction design with the Linux desktop, stabilize networking and establish a model-provider abstraction with explicit permissions, task approvals and activity logging. Developer Mode will first focus on a narrow, end-to-end coding workflow before expanding to additional agents or applications.

Product roadmap
---------------

1. Stabilize native desktop, networking and reproducible virtual-machine builds.
2. Build an AI workspace with model selection, permission boundaries and local/cloud provider separation.
3. Demonstrate Developer Mode on real coding tasks with reviewable edits, test execution and rollback.
4. Run early user validation with developers and knowledge workers; measure task completion, usability and repeat usage.
5. Investigate broader hardware compatibility, distribution, licensing and a commercially sustainable business model.

Collaboration
-------------

FusionOS is seeking technical collaborators, systems engineering expertise, early-user feedback and potential pre-seed mentorship. This public repository is a project portfolio; executable builds and proprietary implementation files are not yet published. A controlled demonstration is available on request, subject to appropriate review.

**Founder:** Mohibullah Sheikh · Pakistan

**Stage:** Early prototype / pre-seed exploration

Third-party Linux components remain subject to their respective licenses. No affiliation with or endorsement by named model providers is implied.
