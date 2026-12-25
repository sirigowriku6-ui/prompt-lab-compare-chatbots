# 🌸 Prompt Lab — Compare Chatbots ✨

### Prompt Engineering + Comparison Between Many Chatbots

> **Live Demo:** https://sirigowriku6-ui.github.io/prompt-lab-compare-chatbots/
> **Repo:** https://github.com/sirigowriku6-ui/prompt-lab-compare-chatbots
> **Author:** Srigowri
> **Certificate Linked:** Naukri Campus — AI Skill Assessment

---

## 📋 Table of Contents
1. What is This Project?
2. Problem Statement
3. Features
4. Tech Stack - Frontend, Backend, Database
5. Architecture Diagram
6. Architecture Explanation
7. Database Design
8. Folder Structure
9. How Prompt Engineering Works
10. How Chatbot Comparison Works
11. Example Results
12. How To Run Locally
13. How To Deploy on GitHub Pages
14. Assumptions & Limitations
15. Future Scope
16. Conclusion

---

## 1. What is This Project?

**Prompt Lab** is a Prompt Engineering playground where you can test ONE prompt on MANY chatbots and see who wins.

Everyone uses ChatGPT, Gemini, Claude, Meta AI — but nobody knows which chatbot is best for which type of prompt.

This project answers:
> "If I give the same prompt to 4 chatbots, who gives the best answer for Creative / Coding / Explain / Business?"

User types a prompt → Selects prompt type → App compares all 4 chatbots with scores and declares a Winner.

---

## 2. Problem Statement

> A prompt that works well on one chatbot may fail on another.
> Example: A poem prompt works best on Claude, but a coding prompt works best on ChatGPT.
>
> Problem: Users waste time copy-pasting same prompt in 4 apps.
> Solution: Build a single lab to compare chatbots side-by-side and learn Prompt Engineering rules.

---

## 3. Features

- ✅ Compare **4 Chatbots** at once: ChatGPT, Gemini, Claude, Meta AI
- ✅ **4 Prompt Types:** Creative, Coding, Explain, Business
- ✅ **Live Scoring:** 0-100 score per chatbot, changes with prompt type
- ✅ **Winner Badge:** Automatically highlights 🏆 Winner
- ✅ **Prompt Engineering Guide:** Role, Task, Context, Format, Example, Constraint
- ✅ **Bad vs Good Prompt Examples**
- ✅ **Colourful, Mobile Responsive UI:** Bright, friendly, happy design
- ✅ **Zero Server Needed:** Runs fully in browser, no API key
- ✅ **Demo Mode:** Scores are illustrative to teach comparison logic

---

## 4. Tech Stack

### Frontend — What User Sees

| Technology | Version | Used For |
| --- | --- | --- |
| HTML5 | 5 | Structure — Header, Prompt Box, Cards, Table, Tips |
| CSS3 | 3 | Styling — Colourful gradients, Cards, Responsive Design |
| JavaScript (Vanilla JS) | ES6+ | Logic — Comparison, Scoring, Rendering |
| GitHub Pages | - | Free Hosting for Live Demo |

**Why Vanilla JS?**
No React, no framework needed. Project is small and educational. Vanilla JS is faster, easier for reviewer to read, and works without `npm install`.

### Backend — Logic Layer

| Technology | Used For |
| --- | --- |
| JavaScript (in `index.html` `<script>` tag) | Acts as Backend — Comparison Engine |

**There is NO separate Node.js / Flask / Django server.**
Backend logic lives inside frontend file. This is called **Client-Side Evaluation**. Perfect for internship because:
- No server cost
- No API key needed
- Reviewer opens link and sees result instantly

If you scale later, same logic can move to Node.js / Python Flask — logic stays same.

### Database — Where Data is Stored

**Current Database: In-Memory JSON Object + Static Table**

We use **NO MongoDB / MySQL / Firebase** because data is small and educational.

| Database Type | File | What It Stores |
| --- | --- | --- |
| In-Memory JSON Object | Inside `index.html` — `scores = {}` | Scores for each chatbot per prompt type |
| Static HTML Table | Inside `index.html` | Strength, Weakness, Best For per chatbot |

**Database Schema — Table: `chatbot_scores`**

| Column | Type | Example | Description |
| --- | --- | --- | --- |
| chatbot_id | String (Primary Key) | ChatGPT | Unique ID |
| chatbot_name | String | ChatGPT (OpenAI) | Full name |
| prompt_type | String | creative / coding / explain / business | Category |
| score | Integer (0-100) | 95 | Score for that type |
| strength | String | Best coding | What it does best |
| weakness | String | Sometimes too formal | What it does worst |
| best_for | String | Coding, Business | Ideal use case |
| is_winner | Boolean | TRUE / FALSE | Is it winner for this prompt? |

**Why This Design?**
- One table is enough — 4 chatbots x 4 types = 16 rows
- Primary Key `chatbot_id + prompt_type` prevents duplicate
- Score column makes winner calculation easy: `MAX(score)`

**Future Database Option:**
If you connect real APIs, move to:
- **SQLite** for local, or **PostgreSQL / Supabase** for cloud
- Store real responses + user votes, same schema.

---

## 5. Architecture Diagram

```mermaid
flowchart TD
    A[👤 User<br/>Opens Live Link] --> B[🌈 Frontend<br/>index.html<br/>HTML + CSS Colourful UI]
    B --> C[⚙️ Comparison Engine<br/>JavaScript Backend Logic]
    C --> D[(🗄️ Database<br/>In-Memory JSON<br/>Scores Table)]
    D --> C
    C --> E[🏆 Winner Calculator<br/>MAX Score]
    E --> F[📊 Dashboard UI<br/>Cards + Table + Winner Badge]
    E --> G[🧠 Prompt Tips<br/>Role, Task, Format, Example]

    style A fill:#FFF7ED,stroke:#FF6B6B,color:#000
    style B fill:#FF6B6B,stroke:#fff,color:#fff
    style C fill:#FFA07A,stroke:#fff,color:#fff
    style D fill:#FFD93D,stroke:#FF6B6B,color:#000
    style E fill:#4ECDC4,stroke:#fff,color:#fff
    style F fill:#FF8FAB,stroke:#fff,color:#fff
    style G fill:#6BCB77,stroke:#fff,color:#fff
