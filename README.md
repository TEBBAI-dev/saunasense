<p align="center"><img src="pictures/banner.png" alt="Sauna SensAI, a personal coach for your sauna. Harvia Challenge, Junction 2025." width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Hackathon-Junction%202025-EB0F35?labelColor=000000" alt="Hackathon: Junction 2025">
  <img src="https://img.shields.io/badge/Challenge-Harvia-EB0F35?labelColor=000000" alt="Challenge: Harvia">
  <img src="https://img.shields.io/badge/Type-Ideation%20%26%20prototype-FFDE59?labelColor=000000" alt="Type: ideation and prototype">
  <img src="https://img.shields.io/badge/Team-Smoothies%20of%20Glory-FF914D?labelColor=000000" alt="Team: Smoothies of Glory">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/React-000000?logo=react&logoColor=EB0F35" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-000000?logo=typescript&logoColor=EB0F35" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-000000?logo=vite&logoColor=FFDE59" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-000000?logo=tailwindcss&logoColor=FFDE59" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Firebase-000000?logo=firebase&logoColor=FF914D" alt="Firebase">
  <img src="https://img.shields.io/badge/Gemini-000000?logo=googlegemini&logoColor=FF914D" alt="Gemini">
</p>

**Sauna SensAI is an idea for a personal sauna coach. It guides you before, during and after a session, and learns what you like for next time.**

> **An ideation project.** Five of us came up with Sauna SensAI in one weekend at [Junction 2025](https://www.hackjunction.com/) in Espoo, Finland, 14 to 16 November. We built a working prototype to show the idea and pitched it to Harvia, who gave us a Harvia sauna sensor for taking part.

## The idea

Sauna is second nature in Finland. For most other people it raises questions: how hot should it be, how long should I stay, and was that good for me? A smart heater can tell you the temperature, but not what to do with it.

| Problem | What SensAI does about it |
|---|---|
| **No personal guidance.** Everyone gets the same room and the same dial | Asks whether you are new or experienced, and starts from there |
| **No coaching.** Beginners have to guess | Gives simple tips and a beginner temperature and time |
| **No idea of your goals.** The sauna doesn't know what you enjoy | Asks how it went: the heat, the scents, how you felt |
| **No summary.** You step out and the session is gone | Shows your session and suggests what to change next time |

**The name** plays on *sensei*, the Japanese word for teacher, and AI.

## How it works

```mermaid
flowchart LR
    A([Hello]) --> B{New to<br>sauna?}
    B -->|Yes| C[Tips and beginner<br>settings]
    B -->|No| D[Choose your own<br>heat, time, music]
    C --> E[Sauna session<br>live heat and humidity]
    D --> E
    E --> F[Quick review]
    F --> G[Advice for<br>next time]
    G -.-> A
    classDef dark fill:#000000,stroke:#EB0F35,color:#FFFFFF
    classDef red fill:#EB0F35,stroke:#EB0F35,color:#FFFFFF
    classDef gold fill:#FFDE59,stroke:#FFDE59,color:#000000
    class A,B,C,D,F dark
    class E red
    class G gold
```

| 1. Welcome | 2. Guidance | 3. Session | 4. Advice |
|---|---|---|---|
| <img src="pictures/welcome.png" alt="SensAI greets you and asks if you are new to sauna"> | <img src="pictures/guide.png" alt="Beginner tips with a recommended temperature of 75 degrees"> | <img src="pictures/session.png" alt="A timer with the target temperature, live temperature and humidity"> | <img src="pictures/recommendation.png" alt="A recommendation for the next session with statistics"> |

<details>
<summary><b>Watch a full session</b></summary>
<p align="center"><img src="pictures/demo.gif" alt="A full session in the app, from the welcome to the recommendation" width="300"></p>
</details>

## Prototype and vision

| What we built in a weekend | Where the idea goes |
|---|---|
| Simulated heat and humidity | Live data from a Harvia sauna sensor |
| Advice from simple rules based on your review | An AI coach that learns from all your sessions |
| SensAI reads its messages aloud with Gemini text to speech | A real conversation, so you can keep your phone out of the sauna |
| A graph of your session | A song made from your session, shared with a QR code |

## Design

Dark and calm like a sauna, with the glow of the stove.

| ![black](https://img.shields.io/badge/-000000-000000?style=for-the-badge) | ![red](https://img.shields.io/badge/-EB0F35-EB0F35?style=for-the-badge) | ![orange](https://img.shields.io/badge/-FF914D-FF914D?style=for-the-badge) | ![gold](https://img.shields.io/badge/-FFDE59-FFDE59?style=for-the-badge) |
|:---:|:---:|:---:|:---:|
| Darkness | Heat | Glow | Light |

## Contributors

<p align="center"><img src="pictures/team.jpg" alt="The five members of Smoothies of Glory on the Junction 2025 stage" width="600"></p>

We are **Smoothies of Glory**. The idea belongs to all five of us.

<table>
  <tr>
    <td align="center" width="170"><a href="https://github.com/Sairanyx"><img src="https://github.com/Sairanyx.png?size=200" width="90" alt="Eduard Rednic"><br><b>Eduard Rednic</b></a><br>Design, video, pitch and deliverables</td>
    <td align="center" width="170"><a href="https://github.com/infrainka"><img src="https://github.com/infrainka.png?size=200" width="90" alt="Inka"><br><b>Inka</b></a><br>App development</td>
    <td align="center" width="170"><a href="https://github.com/gluck243"><img src="https://github.com/gluck243.png?size=200" width="90" alt="Anton"><br><b>Anton</b></a><br>Development and documentation</td>
    <td align="center" width="170"><a href="https://github.com/TEBBAI-dev"><img src="https://github.com/TEBBAI-dev.png?size=200" width="90" alt="TEBBAI-dev"><br><b>TEBBAI-dev</b></a><br>Video and vibes</td>
    <td align="center" width="170"><img src="pictures/smoothies.jpg" width="90" alt="Delano"><br><b>Delano</b><br>Deliverables and a hand in everything</td>
  </tr>
</table>

## Run it

You need [Node.js](https://nodejs.org/) 20.19 or newer.

```bash
git clone https://github.com/Sairanyx/Sauna_SensAI.git
cd Sauna_SensAI/frontend
npm install
npm run dev
```

It runs without any keys. To save sessions between visits, set `VITE_FIREBASE_API_KEY`. The voice also needs a Gemini key and [Netlify](https://www.netlify.com/), see [getTtsAudio.ts](netlify/functions/getTtsAudio.ts).

The original online demo is offline because its Firebase key has expired. This is a hackathon demo, not medical advice.

## Licence

MIT, as in the [original team repository](https://github.com/TEBBAI-dev/saunasense).
