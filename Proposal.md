# Project Proposal

## Executive Summary

## Problem Statement

## Proposed Solution

## Technical Approach

This project uses React and Next.js for the client side, allowing us to create a responsive, modern web application with server-side rendering and SEO optimization. The back end is built with Flask, chosen for its simplicity and flexibility. Both front and back ends are designed to work together through a clear API structure, ensuring smooth data flow and user interactions.

Deployment is automated through GitHub Actions. Pushing changes to the main branch triggers a pipeline that runs tests, builds the application, and deploys it to the UCD-provided virtual machine. Flask runs behind a WSGI server like Gunicorn, and Nginx handles reverse proxying to route traffic effectively.

Testing involves both unit and integration tests. Jest and React Testing Library handle front-end unit tests, while pytest and unittest cover the back end. Integration tests are performed with tools like Cypress, simulating user scenarios end-to-end. CI/CD processes ensure that all tests are run before deployment. Code coverage and performance metrics, such as API response times, are tracked to maintain application quality and reliability.

## Project Objectives

Our project addresses critical global issues through its design and implementation. Ethics is embedded in the development process, ensuring the platform prioritizes inclusivity, accessibility, and fairness in its features and AI functionalities, providing equal opportunities for all learners. To mitigate bias, we curate diverse educational content and adjusted our AI tutor by adding materials that represent various cultures, languages, and perspectives to its knowledge base, fostering an unbiased learning environment. The platform aligns with Sustainability by promoting UN SDG 4 (Quality Education) and SDG 10 (Reduced Inequalities), striving to reduce barriers to education for marginalized groups, including women and children in underserved regions. Its social impact is profound, empowering young people in regions like Afghanistan and Africa with the tools to learn and grow, ultimately contributing to community development and economic opportunities. Lastly, privacy and data protection are safeguarded through robust measures like encryption, compliance with global data protection standards (e.g., GDPR), and minimal data collection, ensuring users' information remains secure and confidential.

## Team qualifications

- Boyuan Zhang(Backend Programmer & Testing Manager): Expert in backend developing. Experienced in testing and validating code.
- Linyu Zhang(Frontend Manager): Proficient in VUE, Java Script, React and have experience in frontend developing. 
- Sichen Li(Technical Director): Expert both in backend and frontend. Master the machine learning algorithm and AI technique.
- Keru Cai(Frontend Programmer): Master React and Java Script. Experienced in frontend developing.
- Ziqin Ma(Backend Manager): Proficient in Java, Python, Springboot and flask. Experienced in backend developing.
- Yuxin Tian(Frontend Programmer): Master React and Java Script. Have lots of experience in frontend developing.

## Project Schedule & Deliverables

