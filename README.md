# Hi, I'm Daniel Bassano aka dotbassa 👋

## About Me

I am a Full Stack Software Engineer with experience designing, building, and operating end-to-end production systems. I have developed platforms from the ground up and taken them into real-world operation, assuming responsibility across development, deployment, infrastructure, security, and early-stage support. I am comfortable working directly with end users and non-technical stakeholders, delivering stable and maintainable solutions with real business impact.

What I am most passionate about is taking real-world problems and translating them into clear technical solutions. I enjoy the full software development lifecycle, from requirements and system design to implementation, deployment, and operation. I continuously refine my skills and actively seek to learn new technologies and approaches to improve the quality and reliability of the systems I build.

Outside of work, I enjoy learning through hands-on experimentation and reading. I am currently setting up a local server environment to deepen my understanding of networking and DevOps concepts. I'm an avid reader of fantasy and speculative fiction; I have read the entire Cosmere books by Brandon Sanderson, i'm currently on the third book of *The Wheel of Time*, and recently developed an interest in web novels, having finished *Shadow Slave* and just started *Lord of the Mysteries*. Fun fact: my favorite pokemon is Totodile.

## My Skills

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured Projects

The following projects are part of a single end-to-end highway infrastructure inventory system developed as a freelance engagement for a Chilean organization modernizing its vial catalog in collaboration with the Ministerio de Obras Públicas (MOP). I designed, implemented, deployed, and operated the entire platform independently, covering backend services, administrative frontend, mobile field applications, and production-grade stress testing.

The system is currently deployed in production and actively used for real-world field operations. It supports offline-first data collection, large-scale asset and photo synchronization, role-based administrative workflows, reporting, and performance validation under concurrent load.

---

### Highway Inventory Backend
Production backend API responsible for managing the complete lifecycle of highway infrastructure assets. It supports mobile synchronization workflows, bulk asset creation, optimized photo uploads, conflict detection, and asynchronous report generation.

Built with FastAPI and PostgreSQL using an async, domain-oriented architecture with clear separation of concerns across API, business logic, and data access layers.

Repository: https://github.com/dotbassa/highway-inventory-backend

---

### Highway Inventory Frontend
React-based administrative web application used by operational and administrative personnel to manage assets, users, contracts, and master data, as well as to generate analytical and geospatial reports.

The frontend follows a modular, feature-based architecture and integrates role-based access control, server-side pagination, and resilient session management.

Repository: https://github.com/dotbassa/highway-inventory-frontend

---

### Highway Inventory Mobile App
React Native mobile application designed for field technicians collecting highway asset data in environments with unreliable connectivity. The app implements an offline-first architecture using local SQLite storage with deferred synchronization.

It supports GPS-validated photography, batch uploads, barcode scanning, and bidirectional master data synchronization with the backend.

Repository: https://github.com/dotbassa/highway-inventory-mobile-app

---

### Highway Inventory Stress Testing Suite
A load and stress testing suite designed to validate backend performance, scalability, and data integrity under real-world usage patterns.

Built with Locust, the suite simulates concurrent field workers performing bulk asset creation, photo uploads, and conflict scenarios, supporting production readiness and capacity planning.

Repository: https://github.com/dotbassa/highway-inventory-stress-test

## Get in Touch

- **[LinkedIn]**(www.linkedin.com/in/dotbassa)


