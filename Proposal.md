# Project Proposal for Prometheus.EDU

## Executive Summary

### Introduction

**Prometheus.EDU** is a comprehensive online education platform designed to provide equitable learning opportunities for underprivileged or restricted communities. Commissioned by the charity NGO **Agape**, the platform includes an online course service called *NousTube* and a community forum named *MetisHub*, both of which facilitate learning, collaboration, and direct support.

### Customer

**Agape**, a global charity non-governmental organization focused on improving access to education in underserved regions, is our primary customer. Agape seeks an intuitive, scalable platform that can deliver high-quality educational resources and interactive learning tools to learners who may otherwise be unable to access formal schooling.

### Products and Services

**Prometheus.EDU** involves the following key modules:

- **NousTube**: An online video course service where users can watch educational content, take notes, and keep track of their progress.
- **MetisHub**: A discussion forum that allows learners to ask questions about course material, engage with peers, and seek assistance from participating NGOs if they face obstacles in their studies.
- **AthenaTutor**: An integrated Retrieval-Augmented Generation (RAG) chatbot within MetisHub that answers learners’ questions by referencing the available course materials.

### Key Technologies:

- **Frontend**: Built using React and Next.js for a modern, responsive user experience.
- **Backend**: Developed with Flask, providing a lightweight and efficient server-side framework.
- **Database/ORM**: Prisma for structured database interactions and seamless integration with the project’s data model.
- **AI/Chatbot**: LangChain to implement the RAG-based AI tutor and manage AI-related workflows.

## Problem Statement

Despite ongoing global efforts, many young people still face significant barriers to quality education—ranging from geographical restrictions and gender-based prohibitions to poverty and inadequate local infrastructure. Agape, in pursuit of its mission to deliver educational equity, has discovered that existing platforms either do not cater to the specific constraints of these learners or lack the interactive support and guidance necessary for sustained learning success.

Consequently, Agape needs a versatile yet user-friendly solution that not only offers structured course content but also provides real-time support from both educators and an AI-based assistant. This platform must be designed to accommodate various limitations in internet connectivity and device usage, ensuring inclusivity and effectiveness for learners from diverse backgrounds.

## Proposed Solution

**MountOlympus Software Company** will develop **Prometheus.EDU**, a unified learning platform combining video courses, peer interaction, and AI-powered guidance. **Prometheus.EDU** will contain the following functionalities that address Agape's needs:

- **Structured Learning via NousTube**: Educational videos and lectures will be curated and hosted on the a module called **NousTube**, with features for taking notes and tracking course completion. The user-friendly interface ensures compatibility with mobile devices and low-bandwidth environments.

- **Community Support through MetisHub**: **MetisHub** will serve as the primary forum for discussions, where learners can post questions, exchange ideas, and receive timely assistance. Additionally, they can reach out directly to partnering NGOs for help regarding study-related hurdles, such as financial constraints or access to learning materials.

- **AI-Powered Assistance with AthenaTutor**: Leveraging retrieval-augmented generation techniques, **AthenaTutor** will reference approved course content to provide quick and accurate answers to learners’ questions. This minimizes the need for constant human intervention while maintaining consistent, fact-checked responses.

- **Robust and Scalable Architecture**: By adopting React and Next.js for the frontend and Flask for the backend, we ensure a flexible, modular design that can be deployed on a variety of infrastructures. Prisma will handle database interactions efficiently, and cloud-based solutions can be leveraged to scale as usage grows.

Through **Prometheus.EDU**, **MountOlympus** will deliver an end-to-end educational ecosystem that breaks barriers to access, fosters community collaboration, and leverages cutting-edge AI to support learners across the globe.

## Technical Approach

This project uses React and Next.js for the client side, allowing us to create a responsive, modern web application with server-side rendering and SEO optimization. The back end is built with Flask, chosen for its simplicity and flexibility. Both front and back ends are designed to work together through a clear API structure, ensuring smooth data flow and user interactions.

Deployment is automated through GitHub Actions. Pushing changes to the main branch triggers a pipeline that runs tests, builds the application, and deploys it to the UCD-provided virtual machine. Flask runs behind a WSGI server like Gunicorn, and Nginx handles reverse proxying to route traffic effectively.

Testing involves both unit and integration tests. Jest and React Testing Library handle front-end unit tests, while pytest and unittest cover the back end. Integration tests are performed with tools like Cypress, simulating user scenarios end-to-end. CI/CD processes ensure that all tests are run before deployment. Code coverage and performance metrics, such as API response times, are tracked to maintain application quality and reliability.

## Project Objectives

Our project addresses critical global issues through its design and implementation. Ethics is embedded in the development process, ensuring the platform prioritizes inclusivity, accessibility, and fairness in its features and AI functionalities, providing equal opportunities for all learners. To mitigate bias, we curate diverse educational content and adjusted our AI tutor by adding materials that represent various cultures, languages, and perspectives to its knowledge base, fostering an unbiased learning environment. The platform aligns with Sustainability by promoting UN SDG 4 (Quality Education) and SDG 10 (Reduced Inequalities), striving to reduce barriers to education for marginalized groups, including women and children in underserved regions. Its social impact is profound, empowering young people in regions like Afghanistan and Africa with the tools to learn and grow, ultimately contributing to community development and economic opportunities. Lastly, privacy and data protection are safeguarded through robust measures like encryption, compliance with global data protection standards (e.g., GDPR), and minimal data collection, ensuring users' information remains secure and confidential.

## Team Qualifications

The core technical team of **MountOlympus Software Company** is listed below (in alphabetical order):

- Boyuan Zhang *(Backend Engineer & Lead Testing Engineer)*: Boyuan is an experienced backend web developer with with hands-on involvement in real-world projects. He also has a good understanding in software testing and server deployment. His curiosity and passion for emerging technologies continually expand his skill set.
- Keru Cai *(Frontend Engineer & UX/UI Designer)*: Keru is a frontend engineer specializing in `React.js` and `JavaScript/TypeScript`, with a keen eye for visual design and user experience. Her creative flair and design acumen allow her to craft intuitive interfaces that enhance user engagement.
- Linyu Zhang *(Lead Frontend Engineer)*: Linyu is a proficient frontend web developer that familiar with technologies like `Vue.js`, `JavaScript/TypeScript` and `React.js`. A highly motivated problem-solver, he consistently delivers effective solutions in a timely manner.
- Sichen Li *(Full-stack Engineer & Lead AI Engineer)*: Sichen has comprehensive experience in both frontend and backend development. He has also worked extensively with large language models and related AI technologies, enabling him to offer innovative perspectives and solutions.
- Yuxin Tian *(Frontend Engineer & Team Manager)*: Yuxin is a skilled frontend developer with extensive industry experience. She excels at building web applications using `React.js` and `JavaScript/TypeScript`, consistently providing intelligent and dependable solutions. As Team Manager, she ensures smooth coordination and timely delivery of project milestones.
- Ziqin Ma(Lead Backend Engineer): Ziqin is a qualified backend web developer that familiar with `Java`, `Python`, `Springboot` and `Flask`. He takes pride in writing robust code and delivering solutions that are both reliable and efficient.


## Project Schedule & Deliverables

