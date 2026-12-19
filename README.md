# Hi, I'm Dev Gami

Full-stack apps, event-driven backends, applied AI and security. Every interface is designed around what the project does, and each project has its own repository and README with setup steps, the design decisions behind it, and what was and wasn't tested.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## Start here

<table>
<tr>
<td width="50%" valign="top">

### [BookYourShow](https://github.com/DevGami/bookyourshow)

<a href="https://github.com/DevGami/bookyourshow"><img src="https://raw.githubusercontent.com/DevGami/bookyourshow/main/docs/seat-map.png" alt="BookYourShow seat map with the view from the chosen seat"></a>

Movie ticket booking with live seat holds, test-mode payments and refunds, and emails sent through Kafka by a Spring Boot service. The database itself guarantees that a seat is never sold twice.

</td>
<td width="50%" valign="top">

### [NexRAG](https://github.com/DevGami/nexrag)

<a href="https://github.com/DevGami/nexrag"><img src="https://raw.githubusercontent.com/DevGami/nexrag/main/docs/screenshot.jpg" alt="NexRAG answer set like a document, with highlighted source passages in the margin"></a>

Ask questions about your documents and get the answer back as a marked-up page, with each source highlighted in the margin. It combines vector and keyword search, and includes the measurements behind that choice.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Kafka Studio](https://github.com/DevGami/kafka-studio)

<a href="https://github.com/DevGami/kafka-studio"><img src="https://raw.githubusercontent.com/DevGami/kafka-studio/main/assets/dashboard.jpg" alt="Kafka Studio drawing partitions as railway tracks and messages as numbered wagons"></a>

Kafka drawn as a railway: partitions are tracks, messages are wagons, and you can see how far behind each consumer group is. It recovers by itself when the broker goes down.

</td>
<td width="50%" valign="top">

### [CrossDoc](https://github.com/DevGami/crossdoc)

<a href="https://github.com/DevGami/crossdoc"><img src="https://raw.githubusercontent.com/DevGami/crossdoc/main/docs/conflicts.jpg" alt="CrossDoc listing conflicting figures between news reports"></a>

Reads several news reports of one event and shows where they disagree. It runs entirely on a CPU, and was tested on real news it had never seen.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [GetMeAChai](https://github.com/DevGami/getmeachai)

<a href="https://github.com/DevGami/getmeachai"><img src="https://raw.githubusercontent.com/DevGami/getmeachai/main/docs/screenshot.png" alt="A creator's page styled as a hand-painted chai stall"></a>

Buy a creator a chai by filling glasses in a carrier. Payments run in Razorpay test mode, and creators' payment secrets are stored encrypted. [Open it](https://getmeachai-seven.vercel.app).

</td>
<td width="50%" valign="top">

### [TerseLink](https://github.com/DevGami/terselink)

<a href="https://github.com/DevGami/terselink"><img src="https://raw.githubusercontent.com/DevGami/terselink/main/docs/screenshot.png" alt="TerseLink label maker printing a short link on red tape"></a>

A link shortener that prints your short link on embossed tape. It has custom names, click counts and rate limiting. [Open it](https://terselink.vercel.app).

</td>
</tr>
</table>

## All projects

### Full-stack apps

| Project | What it does | Built with | Live |
|---|---|---|---|
| [BookYourShow](https://github.com/DevGami/bookyourshow) | Movie ticket booking, from film listing to emailed ticket. With [@mjha616](https://github.com/mjha616) and [@prashampatel1234](https://github.com/prashampatel1234). | Next.js, Express, Spring Boot, PostgreSQL, MongoDB, Redis, Kafka | [Web app](https://bookyourshow-pi.vercel.app) (backend usually off) |
| [GetMeAChai](https://github.com/DevGami/getmeachai) | Pages where supporters send creators a small payment | Next.js, NextAuth, MongoDB, Razorpay | [Open](https://getmeachai-seven.vercel.app) |
| [TerseLink](https://github.com/DevGami/terselink) | Link shortener with custom names and click counts | Next.js, MongoDB | [Open](https://terselink.vercel.app) |
| [PassOP](https://github.com/DevGami/passop) | Password manager that encrypts entries with a key derived from your password | React, Express, MongoDB | |
| [iTask](https://github.com/DevGami/itask) | To-do list with priorities, due dates and search, stored in the browser | React, Vite, Tailwind CSS | |

### Backend systems

| Project | What it does | Built with |
|---|---|---|
| [Kafka Studio](https://github.com/DevGami/kafka-studio) | Live view of topics, partitions and consumer groups | KafkaJS, Socket.IO, React |
| [Redis Live Leaderboard](https://github.com/DevGami/redis-live-leaderboard) | Leaderboard that updates as votes come in | Redis sorted sets, Express |

### AI and machine learning

| Project | What it does | Built with | Live |
|---|---|---|---|
| [NexRAG](https://github.com/DevGami/nexrag) | Question answering over your own documents, with sources | FastAPI, FAISS, BM25, Groq, React | |
| [CrossDoc](https://github.com/DevGami/crossdoc) | Finds conflicting facts across news reports. With [@prashampatel1234](https://github.com/prashampatel1234). | spaCy, Transformers, Streamlit | |
| [Heart-XAI](https://github.com/DevGami/heart-xai) | Heart disease risk prediction with explanations and strict checks against data leakage. With [@mjha616](https://github.com/mjha616). | scikit-learn, XGBoost, SHAP, LIME | [Open](https://heart-xai.streamlit.app) |

### Security

| Project | What it does | Built with | Live |
|---|---|---|---|
| [CryptoVault](https://github.com/DevGami/cryptovault) | File encryption that refuses any tampered byte, plus a lab that breaks classical ciphers live. With [@prashampatel1234](https://github.com/prashampatel1234) and [@mjha616](https://github.com/mjha616). | Python, Argon2id, AES-256-GCM, X25519, Tkinter, Streamlit | [Open](https://cryptovault-lab.streamlit.app) |

### Hackathon

| Project | What it does | Built with | Live |
|---|---|---|---|
| [FortisExam](https://github.com/DevGami/FarAway-Examination) | Exam system designed so that no single person can leak a paper. Team project. | FastAPI, React, Electron, PostgreSQL | [Admin portal](https://far-away-examination.vercel.app) |

### Interface clones

Front-end practice, rebuilt with keyboard access and small screens in mind.

| Project | What it does | Built with |
|---|---|---|
| [Spotify](https://github.com/DevGami/spotify-clone) | Working music player with albums, search and shortcuts | HTML, CSS, JavaScript |
| [X (Twitter)](https://github.com/DevGami/twitter-clone) | Home feed where you can post, like and repost | Tailwind CSS, Vite |
| [Netflix](https://github.com/DevGami/netflix-clone) | Landing page | HTML, CSS |

## Licence

NexRAG is under [GPL-3.0](https://github.com/DevGami/nexrag/blob/main/LICENSE). FortisExam is proprietary. The other projects don't have a licence yet, so please ask before reusing their code.
