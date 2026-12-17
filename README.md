```console
$ npm start

> mohin-khan@1.0.0 start
> node life.js

✔ MongoDB connected
✔ Express server running
✔ React UI mounted
✔ Node.js ready
🚀 Mohin Khan is live — open to Internship / Full-Time roles
```

# `GET /mohin`

```json
{
  "status": 200,
  "data": {
    "name": "Mohin Khan (Pathan Mohinkhan)",
    "role": "Full Stack MERN Developer",
    "location": "Ghogha, Gujarat, India",
    "training": "PGDCA, Red and White Skill Education",
    "cgpa": 8.15,
    "rank": 2,
    "openToWork": true
  }
}
```

## 🗺️ Request Lifecycle

```mermaid
flowchart LR
    A([Idea 💡]) --> B[React<br/>UI]
    B --> C[Express<br/>Routes]
    C --> D{JWT<br/>valid?}
    D -- Yes --> E[(MongoDB)]
    D -- No --> F[401 Try again]
    E --> G([Shipped 🚀])
    F --> B
```

## 📂 `GET /projects`

<sub>Click a route to see the response.</sub>

<details>
<summary><code>200</code> &nbsp;<b>/projects/hospital-management</b> &nbsp;🏥</summary>
<br/>

Hospital Management System on the MERN stack. **Status:** in progress.

</details>

<details>
<summary><code>200</code> &nbsp;<b>/projects/food-dish</b> &nbsp;🍽️</summary>
<br/>

Express/MongoDB API with JWT auth, Cloudinary uploads and Nodemailer integration.

</details>

<details>
<summary><code>200</code> &nbsp;<b>/projects/auth-system</b> &nbsp;🔐</summary>
<br/>

JWT-based signup/login flow with protected routes and session handling.

</details>

<details>
<summary><code>200</code> &nbsp;<b>/projects/quiz-app</b> &nbsp;🧠</summary>
<br/>

Interactive quiz app with dynamic scoring and question flow.

</details>

## ⚙️ `package.json`

<p>
  <img src="https://skillicons.dev/icons?i=html,css,bootstrap,js,react,nodejs,express,mongodb,git,github,vscode,postman" alt="HTML, CSS, Bootstrap, JavaScript, React, Node.js, Express, MongoDB, Git, GitHub, VS Code, Postman"/>
</p>

## 📡 `POST /contact`

| Channel | Endpoint |
|---|---|
| Portfolio | [mohin-pathan.vercel.app](https://mohin-pathan.vercel.app) |
| LinkedIn | [in/mohinkhan16](https://www.linkedin.com/in/mohinkhan16/) |
| GitHub | [@mohinkhan16](https://github.com/mohinkhan16) |

```http
HTTP/1.1 201 Created
Message: "Thanks for visiting. Let's build something together."
```

<sub><img src="https://komarev.com/ghpvc/?username=mohinkhan16&label=Requests+Served&color=6366F1&style=flat-square" alt="Profile views"/></sub>
