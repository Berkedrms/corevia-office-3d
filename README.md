<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Office 3D: AI agents at their desks in a small 3D office">

Ten agents produce ten logs, and nobody reads ten logs. Here each agent is a person in an office. You can see who is busy, who is waiting and who needs you.

<sub>Built on [Claw3D](https://github.com/iamlukethedev/Claw3D) by Luke The Dev · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

![Corevia Headquarters: eight demo agents move between desks, and one answers a question in the chat](docs/corevia/office.gif)

<sub>Recorded in demo mode with sample agents and replies.</sub>

## Look around without setting anything up

Demo mode comes with its own agents, so you do not need an AI backend to try it.

```bash
git clone https://github.com/Berkedrms/corevia-office-3d.git
cd corevia-office-3d
npm install
npm run build
```

Start the demo agents in one terminal:

```bash
npm run demo-gateway
```

Start the office in a second one:

```bash
UPSTREAM_ALLOWLIST=localhost npm run start
```

In PowerShell, write that last line as `$env:UPSTREAM_ALLOWLIST="localhost"; npm run start`.

Open `http://localhost:3000/office`, choose **Demo backend** and press **Connect**. The address is `ws://localhost:18789`.

## What you can do inside

- Talk to any agent, and read its history
- Approve or stop a run before it goes further
- Hold a standup, follow a Kanban board and check usage
- Move the furniture: `/office/builder` lets you plan your own floor
- Give the place your own name, like Corevia Headquarters above

## Connect your own agents

| Backend | Use it when |
|---|---|
| Demo | You want to look around |
| [Hermes](docs/hermes-gateway.md) | You run a Hermes agent |
| OpenClaw | You already have an OpenClaw gateway |
| Custom | You have your own service that speaks HTTP |

If you open the office to other devices, set `STUDIO_ACCESS_TOKEN` first. [SECURITY_HARDENING.md](SECURITY_HARDENING.md) explains the rest.

## In Corevia Labs

This is where the idea for the Corevia Labs dashboard comes from: give an agent a task and it walks to its desk.

## Credits

Corevia Office 3D stands on [Claw3D](https://github.com/iamlukethedev/Claw3D) by Luke The Dev. The core work is theirs and their license applies: see [LICENSE](LICENSE). The original documentation is kept word for word in [UPSTREAM.md](UPSTREAM.md).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Yapay zekâ ajanlarını bir ofiste çalışan kişiler gibi gösteriyor: kim meşgul, kim bekliyor, kimin sana ihtiyacı var bir bakışta görüyorsun. Demo modunda hiçbir yapay zekâ hesabı gerekmeden deneyebilirsin.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · [Agents](https://github.com/Berkedrms/corevia-agents) · [Skills](https://github.com/Berkedrms/corevia-skills) · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · **Office 3D** · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
