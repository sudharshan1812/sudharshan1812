<p align="center">
  <img src="bn.svg" alt="Sudharshan M - Computer Science & Cybersecurity Undergraduate" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sudharshan-manikandan-7a3381372/"><img src="https://img.shields.io/badge/LinkedIn-Sudharshan_Manikandan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/sudharshan1812"><img src="https://img.shields.io/badge/GitHub-sudharshan1812-0F172A?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
   <a href="https://mail.google.com/mail/?view=cm&fs=1&to=sudharshan.mj07@gmail.com&su=Hello%20Sudharshan"><img src="https://img.shields.io/badge/Email-Contact-2563EB?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
 <a href="https://wa.me/919444224114"><img src="https://img.shields.io/badge/WhatsApp-Contact_Me-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
  <img src="https://komarev.com/ghpvc/?username=sudharshan1812&style=flat-square&color=2563EB" alt="Profile views">
</p>

---

## About Me

I'm a **Computer Science student specializing in Cybersecurity**, at **Chennai Institute Of Technology ,Chennai , India**. I build practical software, from secure applications to intelligent systems, and I care about getting the fundamentals right: clean code, solid data structures, and security designed in from the start.

 <p>
  
### 🖥️ Terminal Portfolio

<a href="https://sudharshan1812.github.io/sudharshan-term/"><img src="https://raw.githubusercontent.com/sudharshan1812/sudharshan-term/main/preview.jpg" alt="Terminal portfolio showing eight detection rules with their MITRE ATT&amp;CK techniques and test results" width="100%"></a>

My portfolio is a working security terminal in the browser. It opens with my detection rules, mapped to MITRE ATT&amp;CK, and shows how they hold up against evasion. You can explore all nine projects, use tools such as `sha256`, `jwt` and `cidr`, or play a seven-flag CTF. Prefer clicking? Every section is in the menu.

<a href="https://sudharshan1812.github.io/sudharshan-term/"><img src="https://img.shields.io/badge/Open_the_Terminal-2563EB?style=for-the-badge&logo=gnubash&logoColor=white" alt="Open the terminal"></a>
<a href="https://github.com/sudharshan1812/sudharshan-term"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
</p>

**What I work on**

- **Cybersecurity**: detection engineering, vulnerability analysis, digital forensics, and application security
- **Full-Stack Development**: web applications with Next.js, TypeScript, Python, and PostgreSQL
- **Machine Learning**: AI-assisted tools and intelligent workflows
- **Core CS**: operating systems, databases, OOP, and data structures

**Currently:** building **Credecho** and sharpening my skills in secure development and ML.

---

## Selected Work

<table>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>🛰️ MiniSIEM</h3>
      <h4>Detection rules tested against evasion</h4>
      <a href="https://github.com/sudharshan1812/minisiem"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://minisiem-one.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      MiniSIEM reads Windows process events, runs Sigma-format detection rules mapped to MITRE ATT&amp;CK, and raises alerts. It also tests the rules themselves: each known attack is rewritten automatically with tricks such as split quotes, renamed programs, and Unicode dashes. Cleaning up the command line before matching raised detection from 30 to all 47 attack versions in the test set, which was also used to tune the rules. It shows events that almost matched a rule, tests what an exclusion would hide, and fails the build when a rule gets weaker.
      <br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
      <img src="https://img.shields.io/badge/Sigma_Rules-0F172A?style=flat-square" alt="Sigma Rules">
      <img src="https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square" alt="MITRE ATT&amp;CK">
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>🛡️ RepoGuard</h3>
      <h4>Python vulnerability reachability scanner</h4>
      <a href="https://github.com/sudharshan1812/repoguard"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://repoguard-seven.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      RepoGuard finds vulnerable Python dependencies and shows whether your code can really reach the vulnerable function, with the file, line, and call path as evidence. When the answer is unclear, it says "unknown" instead of hiding the finding. In a benchmark of 50 small programs, it dismissed none of the 31 real problems and removed 14 of 19 false alarms. It also detects leaked secrets and risky calls, and runs as a command-line tool, a GitHub Action, and a web app.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/Static_Analysis-0F172A?style=flat-square" alt="Static Analysis">
      <img src="https://img.shields.io/badge/SARIF-0F172A?style=flat-square" alt="SARIF">
      <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>🕵️ TRACE</h3>
      <h4>AI-assisted cyber forensics</h4>
      <a href="https://github.com/sudharshan1812/TRACE"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
    </td>
    <td width="72%" valign="top">
      TRACE is a research prototype for digital investigation. It brings text and slang analysis, vendor and entity linking, cryptocurrency fund-flow graphs, and an evidence locker into one dashboard. A TF-IDF and LinearSVC model works together with a slang lexicon, so an investigator can see why a text was flagged. Evidence is stored with SHA-256 hashes to detect later changes. It runs on synthetic data, and its results are leads for human review, not proof.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
      <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>🔑 EXIT</h3>
      <h4>The wallet that survives its own shutdown</h4>
      <a href="https://github.com/sudharshan1812/exit"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://exit-proof-wallet.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      EXIT is a team hackathon prototype of a passkey-powered crypto wallet for test networks. Its main idea is that users should prove they can recover their money without the app before they trust it with more. A separate Exit Portal with its own passkey can withdraw funds even when the main app and its server are offline. The smart contract raises the daily spending limit only after a successful recovery rehearsal. It uses test tokens only and has not had an independent security audit.
      <br><br>
      <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
      <img src="https://img.shields.io/badge/ERC--4337-627EEA?style=flat-square&logo=ethereum&logoColor=white" alt="ERC-4337">
      <img src="https://img.shields.io/badge/WebAuthn_Passkeys-0F172A?style=flat-square" alt="WebAuthn Passkeys">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>🎟️ PayFlow</h3>
      <h4>Ticket sales with a verifiable queue</h4>
      <a href="https://github.com/sudharshan1812/payflow"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://payflow-three-beta.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      PayFlow replaces the race for tickets with a random draw that every buyer can check. It publishes a fingerprint of a secret before entries open and reveals the secret after the draw, so any browser can repeat the calculation. Groups sit together where possible, seats are held for a limited time, and unpaid seats go to the next group in the queue. Stripe test payments count only once, and late payments are refunded automatically.
      <br><br>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Stripe_(test_mode)-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe">
      <img src="https://img.shields.io/badge/HMAC--SHA256-0F172A?style=flat-square" alt="HMAC-SHA256">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>📋 CollabBoard</h3>
      <h4>Shared task board without lost moves</h4>
      <a href="https://github.com/sudharshan1812/collabboard"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://collabboard-mauve.vercel.app/demo"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      CollabBoard is a shared task board that also works offline. When two people move the same card, neither move disappears silently: the board shows what happened and lets the person choose. The server enforces column limits even when several people move cards at the same moment, and offline changes are checked for conflicts before they are sent. In a simulation of 6,000 moves, a "last change wins" board lost 361 of them without notice, and CollabBoard lost none.
      <br><br>
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
    </td>
  </tr>
  <tr>
       <td width="28%" valign="middle" align="center">
      <h3>🔐 Credecho</h3>
      <h4>AI credit intelligence for MSMEs</h4>
      <a href="https://github.com/sudharshan1812/Credecho"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
    </td>
    <td width="72%" valign="top">
      CredEcho helps financial institutions evaluate New-to-Credit and New-to-Bank MSMEs that lack traditional credit histories. Instead of relying on past loans, it uses alternative financial indicators such as GST, UPI, cash flow, EPFO, and banking activity. An XGBoost-based machine learning model turns these signals into explainable financial health scores, credit risk assessments, and lending recommendations. I developed the ML pipeline, the FastAPI backend, and the Next.js frontend, including an interactive Financial Health Card and a real-time what-if analysis simulator.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square" alt="XGBoost">
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
      <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
      <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
      <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
  </tr>
  <tr>
    <td width="28%" valign="middle" align="center">
      <h3>⛏️ LithoRisk</h3>
      <h4>ML risk prediction for drilling</h4>
      <a href="https://github.com/sudharshan1812/LithoRisk"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
      <br><br>
      <a href="https://lithorisk.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Live demo"></a>
    </td>
    <td width="72%" valign="top">
      A three-person academic project that predicts drilling risk from both the rock type and the condition of the machine, because the same load can be harmless in soft rock and damaging in hard rock. Four models were compared for rock classification on about 147,000 well-log samples, and Random Forest reached 93.3% accuracy on a random test split. A calibrated XGBoost model estimates machine failure, and both results are combined into a LOW, MODERATE, HIGH, or CRITICAL risk level. It is a research prototype and has not been validated in the field.
      <br><br>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square" alt="XGBoost">
      <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
      <img src="https://img.shields.io/badge/LightGBM-1E293B?style=flat-square" alt="LightGBM">
      <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
    </td>
  </tr>
  <tr>
        <td width="28%" valign="middle" align="center">
      <h3>🤖 Mismatch Coach</h3>
      <h4>AI communication assistant</h4>
      <a href="https://github.com/sudharshan1812/mismatch-coach"><img src="https://img.shields.io/badge/View_Repository-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="View Repository"></a>
    </td>
    <td width="72%" valign="top">
      Mismatch Coach detects moments when a speaker's words and nonverbal delivery don't line up. It uses speech recognition to catch hedging phrases such as "I think," "maybe," and "probably," while facial analysis estimates eye contact over the same period. The two signals are compared within a two-second window to find uncertain wording paired with reduced eye contact, and to recognize confident moments too. It then generates an alignment score with personalized suggestions. The prototype uses keyword rules and timing comparisons, so it flags possible mismatches and does not judge a person's confidence or honesty.
      <br><br>
      <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
      <img src="https://img.shields.io/badge/OpenAI_Codex-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI Codex">
      <img src="https://img.shields.io/badge/Speech_Recognition-0F172A?style=flat-square" alt="Speech Recognition">
      <img src="https://img.shields.io/badge/Facial_Analysis-0F172A?style=flat-square" alt="Facial Analysis">
    </td>
  </tr>
</table>

## Technology Stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white) |
| **Frontend** | ![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)|
| **Backend & Data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white) |
| **Machine Learning** | ![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square) ![Python](https://img.shields.io/badge/Predictive_Modelling-1E293B?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-1E293B?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| **Tools & Platforms** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
| **Security** | ![Cybersecurity](https://img.shields.io/badge/Cybersecurity-F2B84B?style=flat-square&logoColor=black) ![Secure Software Development](https://img.shields.io/badge/Secure_Software_Development-F2B84B?style=flat-square) ![Sigma Rules](https://img.shields.io/badge/Sigma_Rules-0F172A?style=flat-square) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square) ![Static Analysis](https://img.shields.io/badge/Static_Analysis-0F172A?style=flat-square) |
| **Core CS** | ![OOP](https://img.shields.io/badge/OOP-1E293B?style=flat-square) ![Data Structures](https://img.shields.io/badge/Data_Structures-1E293B?style=flat-square) ![DBMS](https://img.shields.io/badge/DBMS-1E293B?style=flat-square) ![Operating Systems](https://img.shields.io/badge/Operating_Systems-1E293B?style=flat-square) |

---

## GitHub Insights

<table>
  <tr>
    <td width="45%" valign="middle" align="center">
      <h3>Language Breakdown</h3>
      <h4>Where most of my code lives</h4>
      <p>A live view of the languages across my repositories, from security tools and machine learning in Python to full-stack web apps in TypeScript and smart contracts in Solidity.</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
      <br>
      <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity">
      <img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML">
      <br><br>
      <a href="https://github.com/sudharshan1812?tab=repositories"><img src="https://img.shields.io/badge/Browse_Repositories-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Browse repositories"></a>
    </td>
    <td width="55%" valign="middle" align="center">
      <a href="https://github.com/sudharshan1812?tab=repositories">
        <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sudharshan1812&theme=tokyonight" alt="Top languages by repo" width="100%">
      </a>
    </td>
  </tr>
</table>

---

## How I Build

<h3 align="center"><i>"Build it to work. Secure it by design. Keep improving it."</i></h3>

<table>
  <tr>
    <td width="25%" valign="top" align="center">
      <h4>🛡️ Secure by Design</h4>
      Security is part of the first design decision, not a patch added at the end.
    </td>
    <td width="25%" valign="top" align="center">
      <h4>🧩 Simple First</h4>
      A clean, working version comes before extra features, and complexity is added only when needed.
    </td>
    <td width="25%" valign="top" align="center">
      <h4>🔍 Explainable</h4>
      Systems should show why they produce a result, as in Credecho's credit scores and RepoGuard's call paths.
    </td>
    <td width="25%" valign="top" align="center">
      <h4>🌱 Always Improving</h4>
      Each project is a chance to learn a new tool and refine how I build.
    </td>
  </tr>
</table>



## Let's Connect

I'm open to internships, collaborations, and conversations about software and security.

<p align="center">
  <a href="https://www.linkedin.com/in/sudharshan-manikandan-7a3381372/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/sudharshan1812"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
</p>

<p align="center"><i>Learning, building, and improving one project at a time.</i></p>
