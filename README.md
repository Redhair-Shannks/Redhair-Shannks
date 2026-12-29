<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Udit Bhatt, final-year B.Tech at IIIT Naya Raipur. I build AI products end to end, then test whether their answers can be trusted.">
</picture>
</p>

**I'm looking for a 6-month, full-time software or AI internship, and I can start right away.** On-site anywhere in India, or remote.

[Resume](https://drive.google.com/file/d/1dvFOOTwCUMAmN__5dnw9YYyOaBZl0WUA/view) · [Portfolio](https://redhair-shannks.github.io) · [LinkedIn](https://www.linkedin.com/in/udit-bhatt-67ba232a3) · [LeetCode](https://leetcode.com/u/SlicedOmellete/) · [Codeforces](https://codeforces.com/profile/Sliced_Omelette)

## Selected work

<a href="https://github.com/Redhair-Shannks/EARTHNET"><img src="./assets/prithvinet.png" align="right" width="42%" alt="PrithviNet compliance dashboard for a factory"></a>

### [PrithviNet](https://github.com/Redhair-Shannks/EARTHNET): pollution monitoring for control boards

Officers track factory emissions, factories file reports, and citizens check the air near them. I co-built the platform, then built its document assistant with Claude Code.

- **What it does:** you ask about a permit or a scanned notice in English or Hindi. It cites the page it used, or says "not found".
- **How I tested it:** [41 automated tests](https://github.com/Redhair-Shannks/EARTHNET/tree/main/pollution%20chatbot/backend/tests), plus [34 questions](https://github.com/Redhair-Shannks/EARTHNET/blob/main/pollution%20chatbot/README.md#how-not-found-works-and-what-the-thresholds-can-and-cannot-do) on when to answer and when to refuse. A large reranking model made 29 right calls and a small one made 23.
- **The trade-off:** the large model took 79 seconds to rank 20 passages on a laptop. The app uses it only when there's a GPU.

React, Node.js, MongoDB, FastAPI, Gemini, Chroma<br>
**[Live demo](https://earthnet-main-frontend.vercel.app/landing/index.html) · [Code](https://github.com/Redhair-Shannks/EARTHNET) · [How the assistant works](https://github.com/Redhair-Shannks/EARTHNET/blob/main/pollution%20chatbot/README.md)**

<br clear="both">

<a href="https://github.com/Redhair-Shannks/NeuroLink"><img src="./assets/neurolink.svg" align="right" width="42%" alt="A typed Hindi reminder becomes structured data, then a phone call"></a>

### [NeuroLink](https://github.com/Redhair-Shannks/NeuroLink): care companion for people with dementia

**Winner, Hack-a-Sol 2025.** Co-built with my team.

- **Reminders that call:** the family types one in Hindi or English. Gemini pulls out the date, time and message, and Twilio phones the patient and reads it in a Hindi voice.
- **Memory quizzes:** journal entries become questions. The model is told to ask only about details that are in the entries.

React Native, Flask, MongoDB, Gemini, Twilio<br>
**[Demo video](https://drive.google.com/file/d/14MgIlDpJ47PESBVyKJyUGTfY6MMNbhMz/view) · [Code](https://github.com/Redhair-Shannks/NeuroLink) · [How the AI works](https://github.com/Redhair-Shannks/NeuroLink#how-the-ai-works)**

<br clear="both">

<a href="https://github.com/2penguin1/Mahyco/"><img src="./assets/mahyco.svg" align="right" width="42%" alt="A plant on the seam between two tiles is counted twice, then merged and counted once"></a>

### [Mahyco Grow](https://github.com/2penguin1/Mahyco/): software engineering intern, Jan to Mar 2026

Plant-health reports from drone photos of crop fields.

- **The problem:** images ran to several GB, and the service crashed on them.
- **What I did:** [saved uploads 1 MB at a time](https://github.com/2penguin1/Mahyco/blob/4701fa1333f3434099c6e12ff79bcf6e2637b4a0/backend/app/services/image_service.py#L34-L48), split each image into tiles, and merged duplicate detections.
- **The result:** reports went from hours to under 5 minutes, and precision rose 40%.

FastAPI, React, MongoDB, Clerk<br>
**[Team repo](https://github.com/2penguin1/Mahyco/) · [My commits](https://github.com/2penguin1/Mahyco/commits/main/?author=Redhair-Shannks)**

### Shipd by Datacurve: freelance machine learning analyst, Mar 2026 to now

15+ accepted Python ML tasks, each checked by automated tests and human review. I placed 1st in a word-order challenge with a PyTorch Transformer trained from scratch.

## Competitions

- **ICPC India 2024:** All India Rank 509 of 1,200+ teams
- **LeetCode:** [Knight, 1,911 rating](https://leetcode.com/u/SlicedOmellete/), top 4.5%, 549 problems solved
- **Codeforces:** [Specialist, max 1447](https://codeforces.com/profile/Sliced_Omelette)
- **Hackathons:** three national wins, at [Hack-a-Sol 2025](https://drive.google.com/file/d/1EZVXjc5HAzHyftgaHslnusx_x8TXWXMW/view), [CodeUtsava 9.0](https://drive.google.com/file/d/1FPQcT_DMXk0tLBrQJo7PnbsCVXfWVzJq/view) and Education for AI

## Tools

- **Languages:** Python, TypeScript, JavaScript, C++, SQL
- **Backend:** FastAPI, Flask, Node.js, Express, MongoDB, MySQL
- **AI:** PyTorch, Gemini, document search with Chroma and reranking
- **Frontend and delivery:** React, Next.js, React Native, Docker, GitHub Actions

Hiring? [Message me on LinkedIn](https://www.linkedin.com/in/udit-bhatt-67ba232a3).
