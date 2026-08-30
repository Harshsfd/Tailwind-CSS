\documentclass[10pt,letterpaper]{article}

% ---------- Packages ----------
\usepackage[
    top=0.45in,
    bottom=0.45in,
    left=0.55in,
    right=0.55in
]{geometry}

\usepackage{enumitem}
\usepackage{titlesec}
\usepackage{hyperref}
\usepackage{xcolor}
\usepackage{tabularx}
\usepackage{array}
\usepackage{ragged2e}
\usepackage{microtype}

% ---------- Hyperlinks ----------
\hypersetup{
    colorlinks=true,
    urlcolor=black,
    linkcolor=black
}

% ---------- General ----------
\pagestyle{empty}
\setlength{\parindent}{0pt}
\setlength{\parskip}{0pt}

\setlist[itemize]{
    leftmargin=14pt,
    itemsep=1pt,
    topsep=2pt,
    parsep=0pt,
    partopsep=0pt
}

% ---------- Section Formatting ----------
\titleformat{\section}
    {\large\bfseries}
    {}
    {0em}
    {}
    [\vspace{-4pt}\hrule\vspace{3pt}]

\titlespacing*{\section}{0pt}{6pt}{2pt}

% ---------- Custom Commands ----------
\newcommand{\resumeSubheading}[4]{
    \vspace{1pt}
    \begin{tabularx}{\textwidth}{@{}X r@{}}
        \textbf{#1} & \textbf{#2} \\
        \textit{#3} & \textit{#4} \\
    \end{tabularx}
    \vspace{-3pt}
}

\newcommand{\resumeProject}[2]{
    \vspace{1pt}
    \begin{tabularx}{\textwidth}{@{}X r@{}}
        \textbf{#1} & \textit{#2} \\
    \end{tabularx}
    \vspace{-3pt}
}

\newcommand{\resumeItem}[1]{
    \item \small{#1}
}

% ---------- Document ----------
\begin{document}

% =========================================================
% HEADER
% =========================================================

\begin{center}

    {\Huge \textbf{Harsh Bhardwaj}} \\[4pt]

    \textbf{
        Software Engineer \;|\; Full-Stack Developer \;|\; Backend Developer
    } \\[5pt]

    Haryana, India
    \;|\;
    +91-8569921708
    \;|\;
    \href{mailto:harshbhardwajsfd@gmail.com}{harshbhardwajsfd@gmail.com}
    \\[3pt]

    \href{https://harshbhardwaj-portfolio.vercel.app/}{Portfolio}
    \;|\;
    \href{https://www.linkedin.com/in/harshsfd/}{LinkedIn}
    \;|\;
    \href{https://github.com/Harshsfd}{GitHub}

\end{center}

\vspace{-3pt}

% =========================================================
% SUMMARY
% =========================================================

\section{Professional Summary}

\small
Software Engineer and Full-Stack Developer with hands-on experience building web applications,
REST APIs, AI-powered applications, and production-oriented platforms using
\textbf{Python, Django, React.js, Node.js, Express.js, TypeScript, and MongoDB}.
Experienced in integrating \textbf{OpenAI, Gemini, Groq, Mistral, Anthropic, LangChain, and Hugging Face}
into practical applications. Strong understanding of API architecture, authentication,
databases, Git, deployment, and software development workflows, complemented by
enterprise networking experience across \textbf{MPLS, SD-WAN, VPN, TCP/IP, and routing/switching}.

% =========================================================
% TECHNICAL SKILLS
% =========================================================

\section{Technical Skills}

\small

\begin{tabularx}{\textwidth}{@{}>{\bfseries}p{1.45in} X@{}}

Languages &
Python, JavaScript (ES6+), TypeScript, C \\

Frontend &
React.js, HTML5, CSS3, Tailwind CSS, Vite, Bootstrap, shadcn/ui, Framer Motion \\

Backend &
Django, Node.js, Express.js, REST APIs, JWT Authentication, ORM \\

Databases &
MongoDB, MySQL, SQLite \\

AI / ML &
OpenAI API, Gemini API, Groq, Mistral, Anthropic, LangChain, Hugging Face, Streamlit \\

DevOps / Tools &
Git, GitHub, Postman, Vercel, Netlify, Render \\

Networking &
TCP/IP, MPLS, SD-WAN, VPN, Routing \& Switching, Cisco IOS \\

\end{tabularx}

% =========================================================
% EXPERIENCE
% =========================================================

\section{Professional Experience}

\resumeSubheading
{Diversified Network and Infra Solutions Pvt. Ltd.}
{Oct 2025 -- Present}
{Network Engineer L1.5 --- Deployed at Airtel UNOC}
{Gurugram, India}

\begin{itemize}
    \resumeItem{Troubleshoot enterprise connectivity incidents across \textbf{MPLS, ILL, SD-WAN, VPN, P2P, and FTTH} circuits while coordinating with NOC and field teams to meet SLA requirements.}
    \resumeItem{Perform end-to-end link troubleshooting including \textbf{ONT, port status, fiber connectivity, media converters, and circuit health} across enterprise customer networks.}
    \resumeItem{Analyze network faults using TCP/IP fundamentals, routing/switching concepts, and structured incident-troubleshooting workflows.}
\end{itemize}

\resumeSubheading
{Pie Infocomm Pvt. Ltd.}
{Aug 2022 -- Sep 2022}
{Junior Software Developer Intern}
{Noida, India}

\begin{itemize}
    \resumeItem{Developed and deployed web modules using \textbf{Python and Django}, contributing to a reported \textbf{30\% improvement in internal process efficiency}.}
    \resumeItem{Optimized REST API performance by \textbf{25\%} through ORM query refinement and reduction of redundant database operations.}
    \resumeItem{Collaborated with frontend engineers to improve application usability, accessibility, and integration between frontend and backend services.}
\end{itemize}

% =========================================================
% PROJECTS
% =========================================================

\section{Selected Projects}

\resumeProject
{Achievers Study Abroad (A-SAC)}
{\href{https://achieversstudyabroad.com/}{Live}}

\begin{itemize}
    \resumeItem{Built a production-oriented education platform using \textbf{React.js, TypeScript, Tailwind CSS, and Framer Motion}.}
    \resumeItem{Implemented lead-generation workflows with \textbf{EmailJS} and applied SEO optimization to improve organic discoverability.}
\end{itemize}

\resumeProject
{MCP Showcase Platform}
{\href{https://github.com/Harshsfd}{GitHub}}

\begin{itemize}
    \resumeItem{Engineered a full-stack platform using \textbf{React.js, Node.js, and Express.js} for managing and presenting dynamic MCP project data.}
    \resumeItem{Designed modular REST APIs with separation of concerns to improve maintainability, scalability, and application security.}
\end{itemize}

\resumeProject
{Multi-AI Chatbot}
{\href{https://github.com/Harshsfd}{GitHub}}

\begin{itemize}
    \resumeItem{Developed a multi-model AI chatbot integrating \textbf{OpenAI, Groq, Gemini, Mistral, and Anthropic} through a unified application interface.}
    \resumeItem{Implemented real-time response streaming, model switching, and authenticated API access for an interactive AI experience.}
\end{itemize}

% =========================================================
% EDUCATION
% =========================================================

\section{Education}

\resumeSubheading
{Government Engineering College, Nilokheri}
{2022 -- 2025}
{B.Tech in Computer Science and Engineering --- CGPA: 7.5/10}
{Haryana, India}

\resumeSubheading
{Government Polytechnic, Nilokheri}
{2019 -- 2022}
{Diploma in Computer Engineering --- CGPA: 8.0/10}
{Haryana, India}

% =========================================================
% CERTIFICATIONS
% =========================================================

\section{Certifications}

\small
\textbf{Python for Everybody} --- Coursera, University of Michigan
\quad | \quad
\textbf{Full Stack Web Development with React and Node.js} --- Udemy
\quad | \quad
\textbf{AI Tools \& Prompt Engineering} --- OpenAI / Hugging Face Practical

% =========================================================
% ACHIEVEMENTS
% =========================================================

\section{Achievements}

\begin{itemize}
    \resumeItem{Solved \textbf{150+ coding challenges} across GeeksforGeeks and HackerRank.}
    \resumeItem{Secured \textbf{2nd place} in the Project Display Event at SIET Nilokheri, 2024.}
    \resumeItem{Led a \textbf{10-member team} as Event Coordinator for the Code 'N' Complete Tech Fest.}
\end{itemize}

\end{document}
