# 💡 LUMI — Adaptive Learning Prototype

LUMI is an early web prototype built for **Jump Thailand Hackathon 2026**. It was presented to the judges to illustrate the proposed learning experience and system architecture before any student testing.

## The concept

The proposed tutor would use learning signals, including the learner’s progress and emotional state, to adapt exercises and guide students with questions and hints.

## Prototype scope

I designed the system architecture and built the web prototype for the presentation. The screens illustrate the intended workflow. The prototype was never used by students or deployed as a learning service, and the proposed tutoring and adaptation features should be read as design goals.

## Example from the presentation

[Open the hackathon prototype](https://lumi-ai-educational-platform.vercel.app/), or run it locally below.

In the presentation scenario, a student gets stuck on an exercise. The proposed tutor offers a hint and adapts the next exercise based on the learner’s progress. This scenario illustrates the design shown to the judges.

## Repository structure

| Folder | Contents |
| --- | --- |
| [frontend](./frontend) | Next.js web prototype |
| [backend](./backend) | Backend code for the prototype |

## Run the web prototype locally

```bash
npm --prefix frontend install
npm run dev
```

Open [localhost:3000](http://localhost:3000).
