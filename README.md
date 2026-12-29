<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Udit Bhatt, final-year B.Tech at IIIT Naya Raipur. I build full-stack products and AI features for pollution control, dementia care and farming.">
</picture>
</p>

**I'm looking for a 6-month, full-time software or AI internship, and I can start right away.** On-site anywhere in India, or remote.

[Resume](https://drive.google.com/file/d/1dvFOOTwCUMAmN__5dnw9YYyOaBZl0WUA/view) · [Portfolio](https://redhair-shannks.github.io) · [LinkedIn](https://www.linkedin.com/in/udit-bhatt-67ba232a3) · [LeetCode](https://leetcode.com/u/SlicedOmellete/) · [Codeforces](https://codeforces.com/profile/Sliced_Omelette)

## Selected work

<a href="https://github.com/Redhair-Shannks/EARTHNET"><img src="./assets/prithvinet.png" align="right" width="42%" alt="PrithviNet compliance dashboard for a factory"></a>

### [PrithviNet](https://github.com/Redhair-Shannks/EARTHNET): pollution monitoring for control boards

Pollution boards have to know which factories are breaking the limits, and act on it. PrithviNet puts the state, its regional officers, factories and citizens on one platform. Co-built with a teammate.

- **A dashboard for each role:** the state sees every region, and officers approve and inspect the factories in theirs. Factories file reports and track their score, and citizens check the air and report pollution.
- **Automatic compliance checks:** every report is checked against the limits, and violations raise alerts. Scheduled jobs update each factory's score every night and flag any that didn't report.
- **Maps, forecasts and planning:** a live map of factories and monitoring stations, a 72-hour air-quality forecast, and a simulator that shows what an emission cut would do.
- **The backend:** 70 REST endpoints with login and role checks, and 10 MongoDB aggregation pipelines behind the dashboards.
- **Document assistant:** answers questions from uploaded permits and reports, and cites the page. I built it with Claude Code. [In testing](https://github.com/Redhair-Shannks/EARTHNET/blob/main/pollution%20chatbot/README.md#how-not-found-works-and-what-the-thresholds-can-and-cannot-do), its larger reranker made 29 of 34 right calls on when to answer.

React, Node.js, Express, MongoDB, FastAPI, Gemini<br>
**[Live demo](https://earthnet-main-frontend.vercel.app/landing/index.html) · [Demo video](https://drive.google.com/file/d/1VYqUQ3ZgPPaINQ9DfDLxsfyzH_QdJEQp/view) · [Code](https://github.com/Redhair-Shannks/EARTHNET)**

<br clear="both">

<a href="https://github.com/Redhair-Shannks/NeuroLink"><img src="./assets/neurolink.svg" align="right" width="42%" alt="A typed Hindi reminder becomes structured data, then a phone call"></a>

### [NeuroLink](https://github.com/Redhair-Shannks/NeuroLink): care companion for people with dementia

**Winner, Hack-a-Sol 2025.** A phone app that helps people with dementia remember their day and helps their family look after them. Co-built with my team.

- **Reminders that phone the patient:** the family types one in Hindi or English. Gemini works out the date, time and message, then Twilio calls and reads it aloud in a Hindi voice.
- **Quizzes from their own life:** spoken or typed journal entries become memory questions. The AI is told to ask only about what the entries say, to keep it from making up memories.
- **"Who is this?":** a photo of a relative brings up their name and a memory linked to them. One saved photo per person is enough.
- **Help in an emergency:** one-tap SOS and live location for the family.

React Native, Flask, MongoDB, Gemini, Twilio<br>
**[Demo video](https://drive.google.com/file/d/14MgIlDpJ47PESBVyKJyUGTfY6MMNbhMz/view) · [Code](https://github.com/Redhair-Shannks/NeuroLink) · [How the AI works](https://github.com/Redhair-Shannks/NeuroLink#how-the-ai-works)**

<br clear="both">

<a href="https://github.com/2penguin1/Mahyco/"><img src="./assets/mahyco.svg" align="right" width="42%" alt="A plant on the seam between two tiles is counted twice, then merged and counted once"></a>

### [Mahyco Grow](https://github.com/2penguin1/Mahyco/): software development engineering intern, Jan to Mar 2026

The product turns drone photos of crop fields into plant-health reports. I owned login and the path from image upload to finished report.

- **Reports in under 5 minutes, down from hours:** the service ran out of memory on images of several GB. I [saved uploads to disk 1 MB at a time](https://github.com/2penguin1/Mahyco/blob/4701fa1333f3434099c6e12ff79bcf6e2637b4a0/backend/app/services/image_service.py#L34-L48) and processed each image in tiles.
- **40% better precision:** I merged duplicate detections where tiles overlap, so a plant on the edge is counted once.
- **Shipped before the AI models were ready:** I built a simulation mode, so the API and my React dashboard didn't have to wait for the model team.
- **Secure access:** password and Clerk sign-in, token checks and role-based permissions.

FastAPI, React, MongoDB, Clerk<br>
**[Team repo](https://github.com/2penguin1/Mahyco/) · [My commits](https://github.com/2penguin1/Mahyco/commits/main/?author=Redhair-Shannks)**

### Shipd by Datacurve: freelance machine learning analyst, Mar 2026 to now

15+ accepted Python ML tasks on images, text and tables, each checked by automated tests and human review. I placed 1st in a word-order challenge with a PyTorch Transformer trained from scratch.

## Competitions

- **LeetCode:** [Knight, 1,911 rating](https://leetcode.com/u/SlicedOmellete/), top 4.5%, 549 problems solved
- **Codeforces:** [Specialist, max 1447](https://codeforces.com/profile/Sliced_Omelette)
- **Hackathons:** three national wins, at [Hack-a-Sol 2025](https://drive.google.com/file/d/1EZVXjc5HAzHyftgaHslnusx_x8TXWXMW/view), [CodeUtsava 9.0](https://drive.google.com/file/d/1FPQcT_DMXk0tLBrQJo7PnbsCVXfWVzJq/view) and Education for AI

## Tools

- **Languages:** Python, TypeScript, JavaScript, C++, SQL
- **Backend:** FastAPI, Flask, Node.js, Express, MongoDB, MySQL
- **AI:** PyTorch, Gemini, document search with Chroma and reranking
- **Frontend and delivery:** React, Next.js, React Native, Docker, GitHub Actions

Hiring? [Message me on LinkedIn](https://www.linkedin.com/in/udit-bhatt-67ba232a3).
