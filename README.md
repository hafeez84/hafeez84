<p align="center">
  <img src="office.webp" alt="Hafizullah at work in the office" />
</p>

# Hi, I'm Hafizullah 👋

I'm a **software engineer** based in Brussels with 7+ years of experience in backend and full-stack work, most of it at [Yields.io](https://www.yields.io/), a fintech whose platform is used by banks such as HSBC, Westpac and BNP Paribas. I'm the primary owner of most of the Yields backend, and outside work I build my own products end to end, from the database to the mobile app, AI-native and spec-first with Claude Code and GitHub Spec Kit.

## 🔭 What I'm working on

- **Yields.io backend:** event-sourced Scala services (Akka/Pekko, Cats Effect, CQRS, DDD), the authorization service and the Spark compute unit. Led three production migrations: Akka → Apache Pekko, Kubernetes volumes → S3-compatible storage, and retiring Kafka-based messaging
- **[Sahada](https://sahada.app):** a mobile app for pickup *halı saha* football in Türkiye: find a match near you, take a seat, meet people and keep playing together. Expo (React Native) app on a Supabase backend (Postgres with row-level security, RPC functions and phone OTP sign-in), with pgTAP tests at the database layer. [Code →](https://github.com/hafeez84/sahada)
- **[Dilim AI](https://github.com/hafeez84/dilim-ai):** an AI dietitian app for Türkiye: a personal calorie plan, portion advice from a photo of the plate, a weekly Turkish menu and one dietitian persona that knows each user. Built spec-first with GitHub Spec Kit (a constitution, 13 user stories, 167 tasks), on Expo and Supabase, with an evaluation harness that compares Claude models on accuracy, safety and cost
- **[AI Job Search Agent](https://github.com/hafeez84/ai-job-search-agent):** a job-search agent for Claude Code, built on the open-source ai-job-search framework. It reads careers pages, scores each opening against my profile, tailors a CV to each posting and applies from my own Firefox through a zero-dependency WebDriver BiDi driver I wrote, with one portal for eleven job boards via Apify
- **Momentum rotation strategy:** a Python research and live-signal pipeline that holds the top 3 US and European ETFs and stocks by 6-month rate of change, rebalanced every two weeks, with a 20% stop-loss and a deceleration filter. Backtests use point-in-time index membership with look-ahead checks; a scheduled job sends buy, sell and stop-loss alerts over Telegram, and a quarterly LLM review suggests new candidates
- **[Qtickers](https://qtickers.com):** a live automated crypto trading platform (Scala backend with Akka HTTP, Flutter app)

Sahada, Dilim AI and AI Job Search Agent are public; the rotation strategy and my Yields.io work stay private.

## 🛠️ Tech I work with

**Languages:** ![Scala](https://img.shields.io/badge/-Scala-DC322F?logo=scala&logoColor=white) ![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)

**Backend:** ![Akka/Pekko](https://img.shields.io/badge/-Akka%20%2F%20Pekko-0B5567) ![Cats Effect](https://img.shields.io/badge/-Cats%20Effect-DC322F) ![Play](https://img.shields.io/badge/-Play-92D13D) ![Flask](https://img.shields.io/badge/-Flask-000000?logo=flask&logoColor=white) ![Django](https://img.shields.io/badge/-Django-092E20?logo=django&logoColor=white) ![Keycloak](https://img.shields.io/badge/-Keycloak-4D4D4D?logo=keycloak&logoColor=white) ![OpenAPI](https://img.shields.io/badge/-OpenAPI-6BA539?logo=openapiinitiative&logoColor=white)

**Architecture:** ![Event Sourcing](https://img.shields.io/badge/-Event%20Sourcing-555555) ![CQRS](https://img.shields.io/badge/-CQRS-555555) ![DDD](https://img.shields.io/badge/-DDD-555555) ![OAuth2/OIDC](https://img.shields.io/badge/-OAuth2%20%2F%20OIDC-555555) ![WebSockets](https://img.shields.io/badge/-WebSockets-555555)

**Front end & mobile:** ![Angular](https://img.shields.io/badge/-Angular-DD0031?logo=angular&logoColor=white) ![NgRx](https://img.shields.io/badge/-NgRx-BA2BD2?logo=ngrx&logoColor=white) ![React](https://img.shields.io/badge/-React-20232A?logo=react&logoColor=61DAFB) ![React Native](https://img.shields.io/badge/-React%20Native-20232A?logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/-Expo-000020?logo=expo&logoColor=white)

**Data:** ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?logo=supabase&logoColor=white) ![Kafka](https://img.shields.io/badge/-Kafka-231F20?logo=apachekafka&logoColor=white) ![Spark](https://img.shields.io/badge/-Spark-E25A1C?logo=apachespark&logoColor=white) ![Pandas](https://img.shields.io/badge/-Pandas-150458?logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?logo=numpy&logoColor=white) ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?logo=jupyter&logoColor=white)

**Cloud & DevOps:** ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white) ![Helm](https://img.shields.io/badge/-Helm-0F1689?logo=helm&logoColor=white) ![Argo CD](https://img.shields.io/badge/-Argo%20CD-EF7B4D?logo=argo&logoColor=white) ![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?logo=jenkins&logoColor=white) ![AWS](https://img.shields.io/badge/-AWS%20%28EKS%2C%20EC2%2C%20S3%29-FF9900) ![Google Cloud](https://img.shields.io/badge/-Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)

**Testing:** ![ScalaCheck](https://img.shields.io/badge/-ScalaCheck-DC322F) ![Testcontainers](https://img.shields.io/badge/-Testcontainers-291A3F) ![pytest](https://img.shields.io/badge/-pytest-0A9EDC?logo=pytest&logoColor=white) ![Selenium](https://img.shields.io/badge/-Selenium-43B02A?logo=selenium&logoColor=white)

**Tools & AI:** ![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/-GitHub-181717?logo=github&logoColor=white) ![Claude Code](https://img.shields.io/badge/-Claude%20Code-D97757?logo=claude&logoColor=white) ![Spec Kit](https://img.shields.io/badge/-Spec%20Kit-24292F?logo=github&logoColor=white) ![GitHub Copilot](https://img.shields.io/badge/-GitHub%20Copilot-000000?logo=githubcopilot&logoColor=white) ![Telegram Bot API](https://img.shields.io/badge/-Telegram%20Bot%20API-26A5E4?logo=telegram&logoColor=white)

## 💬 Recommendations

Recommended on LinkedIn by co-founders of Yields.io and Sport Compass and by my direct managers: [read the recommendations →](https://www.linkedin.com/in/hafizullahqasemi/details/recommendations/)

## 📫 Get in touch

- 👔 [LinkedIn](https://www.linkedin.com/in/hafizullahqasemi)
- 🌐 [hafeez84.github.io](https://hafeez84.github.io/)
- 📧 h.qasemy@gmail.com
