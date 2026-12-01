# Yearwise Highlights in ND

Created: August 20, 2025 12:18 AM
Date: December 31, 2025
Tags: Special Entry

**Yearly Highlights** of [Mir Mursalin Ankur’s](https://encryptioner.github.io/) work in [Nerddevs Ltd](https://www.nerddevs.com/)

*Last Updated: December 01, 2026*

---

**Table of Contents:**

---

# Overall Journey (2019 - 2026)

I started my career as a Software Engineer, always eager to take on challenges and work across different technologies. From the beginning, I explored a wide range of projects—ERP systems, mobile apps, MVPs, Shopify stores, LMS platforms, and more—never limiting myself to one stack or domain. I worked on both legacy systems and greenfield projects, always aiming to deliver maintainable, business-driven solutions.

In 2022, I grew into the role of Senior Software Engineer. Here, I focused on designing scalable architectures, leading requirement analysis, and guiding teams through complex projects. I had the opportunity to contribute to impactful solutions—such as travel platforms, educational systems, and government reporting tools—while also helping to define stronger engineering standards within the team. This stage deepened my technical expertise and strengthened my ability to align solutions with real business needs.

By 2024, I had advanced to Lead Software Engineer, where my responsibilities expanded to both technical leadership and mentorship. I guided multiple high-impact projects from concept to production, delivering platforms that scaled to 200k+ users, with some serving over 80k monthly active users. I introduced automation pipelines, CI/CD workflows, and productivity tools that became part of the team’s culture. Alongside project delivery, I trained interns, mentored juniors, conducted technical sessions, and shared insights through blogs and presentations—investing in both people and processes.

Throughout each stage of my career, I have stayed true to a few principles: learn continuously, share knowledge openly, and focus on creating solutions that drive real impact. Mistakes became opportunities to improve, teammates became partners in growth, and every project became a chance to push both technical and human boundaries.

### **Programming Languages & Expertise**

- **Full-Stack Web Development**: JavaScript/TypeScript, PHP, Python (Node.js, Express, Laravel, Django)
- **Mobile Development**: Dart/Flutter, Java (Android), JavaScript (React Native)
- **Database Technologies**: MongoDB, PostgreSQL, Redis, MySQL
- **AI & Machine Learning**: Python (OpenAI API integration, real-time processing)
- **Systems Programming**: Shell scripting, Server administration

### **Framework & Technology Proficiency**

- **Frontend**: Vue.js, React, TypeScript, Tailwind CSS, HTML5/CSS3
- **Backend**: Node.js, Express, NestJS, Django, Laravel, PHP
- **Mobile**: Flutter, React Native, Android Native
- **DevOps & Infrastructure**: Docker, CI/CD pipelines, AWS, Bitbucket Pipelines, PM2
- **Database & Caching**: MongoDB, PostgreSQL, Redis, Database optimization
- **Cloud & Deployment**: AWS (S3, CloudFront), Heroku, VPS deployment

### **Enterprise & Business Solutions**

- **ERP Systems**: Full-scale enterprise resource planning solutions
- **Learning Management**: Educational platforms with multi-company architecture
- **Subscription Management**: Payment systems, feature toggles, user lifecycle
- **Real-time Systems**: Chat applications, audio processing, streaming responses
- **Blockchain Development**: NFT platforms, smart contracts, Ethereum integration

### **Leadership & Project Management**

- **Team Leadership**: Mentoring interns, guiding junior developers, technical sessions
- **Project Analysis**: Requirement gathering, estimation, proposal creation
- **Quality Assurance**: Code reviews, testing frameworks, production stability
- **Client Relations**: Stakeholder communication, project presentations

### **Development Philosophy & Practices**

- **Business-Driven Solutions**: Aligning technical decisions with business impact
- **Scalable Architecture**: Designing systems for growth and maintainability
- **Knowledge Transfer**: Documentation, team training, technical presentations
- **Quality First**: Testing frameworks, code standards, production reliability
- **Continuous Learning**: Staying current with technology trends and best practices

---

# 2026: Product Scale-Up, Multi-Stream Delivery & AI-Assisted Engineering

## Major Contributions & Improvements

- **Learner and Parent Experience:** Shipped the parent portal, student portal and dashboard, guardian panel and discussion board on Biddaan, giving families visibility into progress and a way to communicate
- **Deeper Learning Product:** Delivered an offline quiz system, question bank allocation, a creative-question and LaTeX question paper builder, batch course payment mode, flexible bundle courses and branch management
- **Access, Billing and Insights:** Reworked role-based access control down to route and package-level permissions, added per-company SMS templates and subscription usage tracking, and built per-company usage insights (traffic, CDN and S3 usage, cost estimates and statements) across Admin, Student and EMS
- **Scale, Quality and Reliability:** Moved the student portal to a multi-node setup with tuned nginx and cut its CPU and bandwidth use; moved backend builds into the pipeline with release tarballs rolled across autoscaler nodes to save build minutes; drove lint errors from 200+ to 0 after a security audit, added git pre-push hooks, reviewed 480+ PRs and supported 44+ deployments in H1, and cut image storage 96% (793 MB to 30 MB) with a WebP migration
- **Biddaan EMS:** Stood up a new school-management product from an empty repo to a dev server with an automated pipeline in about two weeks, then added bKash integration for subscription payments and SMS purchase and a redesigned company payments and subscription flow (bills, prepaid credit, refunds, pause and resume)
- **New Delivery Streams:** Delivered an Electron application for FahamTech Aristo Pharma in about 7 working days, hardened and released the FT platform as transition owner (secret rotation, device limits, super-admin-only data exports) and onboarded Sijdah Academy from scratch

---

# 2025: Cutting-Edge AI Integration & Advanced System Architecture

## Major Contributions & Improvements

- **Revolutionary AI Integration**: Pioneered real-time audio chat systems with multi-AI model architectures, enabling seamless voice interactions across multiple platforms
- **Advanced Subscription Management**: Designed sophisticated feature toggle systems tied to subscription plans, enabling continuous delivery of new features without disrupting user experience
- **Enterprise-Grade SaaS Architecture**: Implemented multi-company SaaS solutions with comprehensive isolation, scalable infrastructure, and performance optimization
- **System Migration Leadership**: Led comprehensive migrations and modernization efforts while maintaining zero-downtime deployment standards
- **Strategic Technical Leadership**: Expanded from individual contributor to technical mentor, conducting requirement analysis for enterprise solutions and establishing development best practices across teams

## Shopify CRM Chat

### Storefront (Extension)

- **Highlights**
    - **Chat Widget**: Built a sample chat widget extension for customer interactions.
    - **AI Integration**: Worked on chat backend with testing and streaming response support.
    - **MCP Integration & Documentation**: Added support for Bitbucket MCP integration and updated documentation for further use.

### Admin (Embedded App)

- **Highlights**
    - **Project Setup**: Initialized app template and cursor rules.
    - **File Upload**: Implemented file upload system for AI training.
    - **Knowledge Base**: Implemented options to modify the knowledge base and change training data.

## Biddaan

### Public (Full-Stack Website)

- **Highlights**
    - **Package Updates and AI Support**: Maintained and updated dependencies to stay up to date. Designed marking quizzes with AI support.
    - **Type Safety**: Implemented comprehensive TypeScript type definitions for i18n and API responses.
    - **Performance Optimization**: Enhanced memory management and added monitoring for production systems.
    - **Internationalization**: Expanded multi-language support with backend translation keys and error handling.
    - **Bitbucket Integration**: Added MCP server integration for enhanced development workflow.

### Admin (Full-Stack Website)

- **Highlights**
    - **Subscription plan tied to feature toggle**: Designed subscription plan with feature toggle for continuous delivery of new features.
    - **SEO Management**: Implemented comprehensive SEO handling system for companies with student portals.
    - **Company Payment System**: Developed company payment history and management features with subscription plans.
    - **Dynamic Fields**: Enhanced dynamic field system with company-wise filtering and deletion capabilities.
    - **CI/CD & Scripting**: Designed multiple pipelines for dev and production deployment and maintained scripts for build, nginx setup, and more.

### Promotional (Static Website)

- **Highlights**
    - **SEO & Analytics Implementation**: Integrated Google Tag Manager, canonical URLs, robots.txt, sitemap generation, and comprehensive SEO optimization for better search engine visibility and analytics tracking.
    - **Infrastructure & Deployment**: Set up Bitbucket CI/CD pipelines, PM2 process management, S3/CloudFront serving, and automated deployment workflows for production and staging environments.
    - **UI/UX Enhancements**: Redesigned hero sections, updated navigation, improved responsive design, added testimonials, and implemented a modern portfolio-style project showcase with proper branding and contact information.
    - **Performance Optimization & CDN Integration**: Enhanced website loading speed through WebP image conversion, CloudFront CDN integration, image optimization, and build script improvements for a better user experience.
    - **Multi-Language Support**: Developed complete Bengali language support with language switching functionality, font weight optimization, and localized content for the entire website, including navigation, footer, and all major sections.

## BD Gas

### Admin (Full-Stack Website)

- **Highlights**
    - **Excel Sheet Generation & Management**: Developed comprehensive Excel sheet generation system with .NET integration for gas field data processing, including reference sheet validation and multiple sheet upload capabilities.
    - **Data Entry System Enhancement**: Built robust daily data entry forms for multiple gas fields (Bakhrabad, Habiganj, Meghna, Titas, Narsingdi) with role-based access control and validation.
    - **Admin Dashboard & Reporting**: Implemented an advanced admin dashboard with real-time report status, download functionality, and role-based navigation for operation admins and site admins.
    - **Queue Management & Error Handling**: Developed a sophisticated queue handling system for Excel processing with proper error handling, loading states, and file management for production stability.
    - **Reference Sheet Validation**: Created an intelligent reference sheet validation system that handles missing sheets gracefully and provides proper error messaging for first-of-month scenarios.

## FT Education

### Public (Full-Stack Website)

- **Highlights**
    - **Project Export**: Helped export the project to a different team.
    - **Deployment**: Support handling DDOS attacks and manage server load.

### Admin (Full-Stack Website)

- **Highlights**
    - **Multi-Company Architecture**: Implemented comprehensive company isolation system across all modules.
    - **Style and View Configuration**: Implemented isolated theme and style configuration for different companies handled via CloudFront public file for faster access.

## AI Mate & AI Seek

### App (Cross-Platform App)

- **Highlights**
    - **YouTube Transcript Ingestion**: Added YouTube transcript service and test rollout.
    - **Multi-AI Model & Realtime Audio Chat Architecture Planning**: Designed and planned implementation strategy for supporting multiple AI models and handling real-time audio chat.
    - **Technical Leadership & Mentorship**: Guided fellow developers through implementation phases, conducted code reviews, and provided technical direction for feature development.
    - **Quality Assurance & Optimization**: Performed comprehensive testing, UI/UX reviews, and suggested performance improvements to enhance app responsiveness and user experience.
    - **Play Store Release**: Designed Play Store release and reviewed objections to handle different restrictions and rules updates.

### Public (Full-Stack Website)

- **Highlights**
    - **Realtime Chat Platform**: Added input audio transcription, session time limits, and saving realtime chats under conversation threads.
    - **Audio Quality & Controls**: Introduced input noise reduction and feature flag to enable/disable real-time API usage.
    - **Model Compatibility**: Updated model names/aliases and handling across app versions; aligned with the latest OpenAI package.
    - **YouTube Transcript Ingestion**: Enabled YouTube caption/transcript fetching and client-side support for transcript-based processing.
    - **API/Data Hardening**: Improved schema and payload handling, refined DTOs and projections for real-time flows.

### Admin (Full-Stack Website)

- **Highlights**
    - **Realtime Chat Admin Controls**: Introduced admin-side controls for real-time chat (enable/disable, session time) and UI improvements.
    - **CI/CD Hardening**: Upgraded pnpm and streamlined build pipeline for reliable releases.
    - **Release Orchestration**: Coordinated multiple releases and dev and prod merges.

## PixelsCraft

### App (Cross-Platform App)

- **Highlights**
    - **Multi-AI Model Architecture Planning**: Designed and planned implementation strategy for supporting multiple AI models to enhance image generation capabilities and user choice.
    - **Technical Leadership & Mentorship**: Guided fellow developers through implementation phases, conducted code reviews, and provided technical direction for feature development.
    - **Quality Assurance & Optimization**: Performed comprehensive testing, UI/UX reviews, and suggested performance improvements to enhance app responsiveness and user experience.

### App (Backend)

- **Highlights**
    - **Advanced AI Features**: Enhanced image generation with support for multiple AI models, background removal, image editing, and advanced quality controls.
    - **Subscription System Enhancement**: Improved subscription management with sandbox testing, better error handling, and enhanced purchase verification.
    - **Performance Optimization**: Implemented file upload improvements, memory optimization, and enhanced API response handling for better scalability.
    - **Template Management**: Developed sophisticated image template system with version filtering, user preferences, and dynamic content generation.
    - **Production Stability**: Focused on bug fixes, performance improvements, and maintaining production stability with comprehensive logging and monitoring.

### Admin (Full-Stack Website)

- **Highlights**
    - **Template Versioning**: Added support for versioning image templates.
    - **Schema/Model Hardening**: Refined schema and model for stability.
    - **CI Reliability**: Enforced strict pnpm version in Bitbucket pipelines.

## Second Line & Second Text

### App (Backend)

- **Highlights**
    - **Call Information Management**: Implemented comprehensive call info storage system with spammer call ratio tracking and enhanced logging mechanisms for better call analytics.
    - **Code Quality Enhancement**: Introduced auto-linting processes and cleaned up unnecessary files while maintaining proper documentation standards.
    - **System Monitoring**: Enhanced log message systems and direction-finding capabilities for improved debugging and system maintenance.

### Admin (Full-Stack Website)

- **Highlights**
    - **Anti-Spam Enhancement**: Implemented call ratio tracking in anti-spam rules and system settings with default field configurations for improved spam detection.
    - **Admin User Management**: Added sample admin user creation functionality with enhanced login page routing documentation and system configuration improvements.
    - **Documentation Enhancement**: Updated HTML comments, fixed typos, and improved README documentation for a better developer experience and system understanding.

## Various

### Deployment: Pithy Engineering (Full-Stack Website)

- **Highlights**
    - **Full-Stack Web Application Architecture**: Quickly grasped a complete NestJS-based admin panel application with TypeScript, Tailwind CSS, EJS templating, and modern web technologies, where authentication guards, file upload capabilities, caching mechanisms, and security features were implemented.
    - **CI/CD Pipeline Implementation**: Developed sophisticated Bitbucket Pipelines configuration for automated deployment with SSH-based server management, parallel execution support, and custom deployment triggers.
    - **Production Deployment Infrastructure**: Established an expansive production deployment pipeline with PM2 process management and NGINX with SSL certificate.
    - **Package Management Modernization**: Migrated the project from npm to pnpm package manager for better performance and disk space efficiency.
    - **Project Documentation & Developer Experience**: Created expansive documentation covering tech stack specifications, setup instructions, build processes, and production deployment guidelines.

## Others

### Requirement Analysis & Project Proposal

- **Highlights**
    - **Customized ERP for Sonar Bangla Hardware**: Designed a cost-efficient solution from a 50+ page requirement document provided by the client.
    - **BD Gas Deployment Migration**: Focused on migration to on-premises Windows Server from AWS.
    - **HopNGo Online Travel Agency**: R&D and planning for travel itinerary with customizable hotel, air, and car rental system for customers and admin panel.
    - **Palli Biddut Somiti (PBS)**: Analyze the requirements related to HR, Payroll, and Training of PBS.
    - **Smart Job Matching Platform**: Analysis and estimation for MVP project with multi-lingual support.
    - **BGFCL School**: Planning and estimation for a complete school management system for Students, HR, Payroll, Accounting, Payment, and so on.

### Presentation

- **Highlights**
    - **August 2025**: Review pitch deck for Biddaan.
    - **July 2025**: Tech session on [Automation of Daily Workflow](https://github.com/Encryptioner/blogs/blob/master/presentations/Automation%20of%20Daily%20Workflow%20Presentation.md).
    - **July 2025**: Tech session on [Hands-on Coding of Basic Application Tools](https://github.com/Encryptioner/blogs/blob/master/presentations/Hands%20on%20Coding%20of%20Basic%20Application%20Tools.md).

---

# 2024: Leadership Excellence & Enterprise AI Solutions

## Major Contributions & Improvements

- **Technical Leadership Promotion**: Advanced to Lead Software Engineer role, acknowledging exceptional project management and technical mentorship capabilities
- **Enterprise-Scale Platform Delivery**: Successfully served educational platforms to 80k+ students monthly with robust performance and reliability
- **Advanced AI Chat Systems**: Pioneered embeddable AI chat widgets for multi-company deployment with comprehensive customization and integration capabilities
- **Industrial Reporting Solutions**: Led comprehensive system analysis and modernization for complex government gas field reporting systems
- **Scalable Architecture Design**: Implemented sophisticated file processing capabilities and performance optimization across multiple enterprise platforms
- **Cross-Stack Technical Mentorship**: Expanded expertise across diverse technology stacks while mentoring team members and conducting strategic project estimation

## BD Gas

### Admin (Full-Stack Website)

- **Highlights**
    - **System Analysis & Proposal**: Conducted a comprehensive analysis of the existing manual Excel-based gas field reporting system and designed a fully automated solution supporting multiple gas fields and admin roles.
    - **Architecture Design**: Proposed modular system architecture with Super Admin and Admin sections, including mock UI designs for data entry, reporting, and multi-field management capabilities.
    - **Adaptive Solution**: Successfully pivoted from a full automation proposal to a hybrid solution when budget constraints emerged, delivering reporting features on top of the existing Excel system with multi-admin support.

## AI Chat Bot

### Bot (Full-Stack Website)

- **Highlights**
    - **Embeddable Chat Widget Development**: Built a complete embeddable AI chat interface that can be integrated into any website using a simple script tag.
    - **Real-time Chat Architecture**: Implemented WebSocket-based real-time messaging system with conversation history management, authentication, and company-specific chat isolation.
    - **CSS Isolation & Performance Optimization**: Developed shadow DOM implementation to prevent CSS conflicts with host websites and optimized script loading for faster chatbot initialization.
    - **Production Deployment & DevOps**: Set up comprehensive deployment pipeline with PM2 process management, Docker containerization, and AWS S3/CloudFront integration for scalable production hosting.
    - **UI/UX Enhancements & Component Architecture**: Created modular Vue.js components with loading states, notification systems, chat history management, and responsive design for seamless user experience across different websites.

### Admin (Full-Stack Website)

- **Highlights**
    - **AI Training System Development**: Built comprehensive AI model training infrastructure with checkpoint support, job status tracking, and validation systems for company-specific training data management.
    - **Admin Dashboard Enhancement**: Developed advanced responsive admin interface with JSON viewer, training data formatting, and company-wise data filtering capabilities for better data visualization and management.
    - **Database & Security Implementation**: Implemented root admin creation on database initialization and enhanced the authentication system with proper user role management and security protocols.
    - **Company Query Management**: Created automated company queries update script with cyclic dependency resolution for efficient data synchronization across the platform.
    - **Full-Stack Architecture**: Contributed to building monorepo architecture with Vue.js frontend, Express.js backend, MongoDB database, properly linted TypeScript, comprehensive testing, and deployment pipeline.

## FT Education

### Public (Full-Stack Website)

- **Highlights**
    - **Coupon & Bundle Course Support**: Implemented coupon support for course payment and handling bundle courses.
    - **Exam System**: Developed complete quiz/exam platform with scoring, leaderboards, and time-based assessments.
    - **Cloud Infrastructure**: Integrated signed and unsigned AWS CloudFront for content delivery and S3 for file storage.
    - **Dynamic Content**: Built company-specific configurations and dynamic page management system.
    - **SEO Optimization**: Enhanced search engine optimization with meta tags and structured data.

### Admin (Full-Stack Website)

- **Highlights**
    - **Content Admin and Question Bank**: Specialized admin role was created to handle the question bank, upload questions to support easy quiz creation.
    - **Company Cache System**: Built caching mechanism for company data to improve performance.
    - **Sub Programs and YouTube Courses**: Implemented sub programs for courses and handled showing YouTube courses categorically by fetching the playlist.
    - **Dynamic Routes & Pages**: Developed configurable route popups and an editable route management system to show specialized pages for courses.
    - **Answer Sheet Marking**: Created marking system for marker admins with answer sheet management.

## AI Mate & AI Seek

### App (Cross-Platform App)

- **Highlights**
    - **Image-enabled Chats**: Sent images as byte strings; handled text-only/image flows; regenerated response support.
    - **Favorites & Home UX**: Redesigned home page with template favorites toggle and sorted templates.
    - **Release Engineering**: Maintained iOS setup and Podfile management; Android/iOS version/build bumps; SDK/lockfile consistency.
    - **Quality & Safety**: Ensured type fixes, function arg bugfixes, log cleanup, clearer conditions, and state handling.
    - **Subscription/UX polish**: Introduced the terms button in the subscription page and dynamic refinements of color/icon/UI.

### Public (Full-Stack Website)

- **Highlights**
    - **Web Subscriptions (Paddle)**: Implemented checkout, product listing, cancel, upgrade, and payment method updates with webhook verification and customer sync.
    - **Model Lifecycle & UX**: Set sensible default config, removed deprecated models, improved model selection UI/logic.
    - **AI Chatbot on Web**: Deployed/iterated the site chatbot widget with lazy loading and conditional rendering.
    - **Conversation Archiving**: Optimized storage to keep only necessary fields and refined delete handling.
    - **Template Features & Gating**: Added favorites, version-gated templates (e.g., YouTube), and reduced non-stream conversation code.

### Admin (Full-Stack Website)

- **Highlights**
    - **User Usage Analytics Dashboard**: Built user usage reporting with filters (date ranges, platform), totals, and default sorting.
    - **Conversation Insights**: Shipped conversation list and user-level conversation modal for deeper visibility.
    - **Data Table UX & Performance**: Enhanced lazy-loaded tables with per-table selection and helper component updates.
    - **LLM Model Lifecycle**: Updated OpenAI conversation models, set default configs, and removed deprecated models.

## PixelsCraft

### App (Cross-Platform App)

- **Highlights**
    - **Subscription Management Enhancement**: Fixed subscription verification issues and improved purchase flow with better user feedback.
    - **Platform Updates**: Updated Flutter SDK requirements and maintained compatibility with the latest platform versions.
    - **iOS Release Preparation**: Updated iOS build configurations and version management for App Store deployment.
    - **Performance Optimization**: Improved app performance and resolved platform-specific issues for both Android and iOS.
    - **Version Management**: Maintained consistent version control and build management across multiple releases.

### App (Backend)

- **Highlights**
    - **AI Image Generation Core**: Developed the main AI image generation system with DALL-E integration, image upload/editing APIs, and credit-based usage system.
    - **Subscription & Payment Integration**: Implemented Apple App Store and Google Play Store subscription systems with server-side verification and purchase history tracking.
    - **Basic API Architecture**: Created foundational REST APIs for user operations, conversation management, and template handling with proper error handling and validation.
    - **Production Infrastructure**: Established comprehensive production deployment with Docker, Redis caching, MongoDB optimization, and monitoring systems.

### Admin (Full-Stack Website)

- **Highlights**
    - **AI & Templates**: Updated OpenAI models; improved template token handling and related naming cleanup.
    - **Code Quality & Repo Hygiene**: Removed unused code/APIs; key renames; app/project name updates; .gitignore and README refinements.

## Genius

### App (Backend)

- **Highlights**
    - **Multi-format File Ingestion**: Implemented text extraction services for PDF, DOC/DOCX, PPTX, and TXT with extension checks and updated dependencies.
    - **Extractor Architecture Refactor**: Generalized the extraction function, reorganized ExtractDataFromFile, and removed unnecessary packages/files.
    - **Model Configuration UX**: Added preferred/default/free model selection, returned available models on demand, and updated settings schema/types.
    - **Logging Polish**: Improved logs and minor refactors for readability and consistency.
    - **Conversation Hygiene**: Streamlined deletion and archived only necessary conversation data.

### Admin (Full-Stack Website)

- **Highlights**
    - **New Model Integration & Release**: Planned and merged new AI models across services to expand AI capability and choice.
    - **Model & Config Hardening**: Updated model configs, removed unused constants, and simplified redundant settings declarations.
    - **Type-safety & Validation Polish**: Tightened types, validations, and UI consistency for admin workflows.
    - **Feature Controls**: Introduced visibility control for limits to simplify UX and experimentation.
    - **Dependency Hygiene**: Updated lockfile and performed small stability/cleanup tasks.

## Fax App

### App (Backend)

- **Highlights**
    - **Complete Backend Infrastructure Setup**: Established the entire fax application backend from scratch with comprehensive authentication, user management, subscription handling, push notifications, file services, and MongoDB integration.
    - **Document File Conversion System**: Implemented LibreOffice-based document conversion service to convert DOCX files to PDF format with proper validation and error handling.
    - **Firebase Push Notification Integration**: Set up Firebase push notification service with proper initialization and configuration for mobile app communication.
    - **Subscription Management System**: Built comprehensive subscription handling system with Apple and Google Play Store integration, including subscription history tracking and validation services.
    - **Package Management & DevOps**: Consistently updated Node.js versions, TypeScript configurations, and resolved package dependencies while maintaining CI/CD pipeline compatibility.

### Admin (Full-Stack Website)

- **Highlights**
    - **Complete Admin Panel Foundation**: Built the entire admin interface from scratch with Vue.js, including user management, push notification controls, settings management, and responsive design.
    - **Advanced User Filtering System**: Implemented comprehensive user filtering capabilities, including date-based filtering and enhanced user list management with real-time search functionality.
    - **Admin Dashboard Components**: Developed reusable UI components, including data tables, form helpers, modals, file upload handlers, and pagination systems for efficient admin operations.
    - **Settings & Configuration Management**: Created a centralized settings management system allowing administrators to configure application parameters and mobile app configurations.
    - **Code Quality & Maintenance**: Implemented automated linting, TypeScript upgrades, and maintained consistent code quality standards across the entire admin platform.

## Boilerplate

### Mobile App Backend

- **Highlights**
    - Designed the approach to create a boilerplate from an existing project for later use.
    - Added commands, scripts, and pipelines for consistent monorepo management.
    - Updated linting for a cleaner dev loop.

### Mobile App Admin (Full-Stack Website)

- **Highlights**
    - **Mobile App Admin Boilerplate Foundation**: Initial project setup and configuration with TypeScript support, establishing the foundational architecture for the mobile app admin interface.
    - **Package Modernization & TypeScript Enhancement**: Updated TypeScript-related packages and package versions, implementing modern development standards and dependency management practices.
    - **Advanced User Management System**: Implemented comprehensive user filtering capabilities, including date-based filtering, search keyword enhancements, and user list management features for improved admin functionality.
    - **Development Infrastructure & Code Quality**: Established auto-lint fixes, updated Node.js versions for compatibility, resolved server-side type errors, and configured deployment pipelines for streamlined development workflow.
    - **Boilerplate Documentation & Configuration**: Enhanced documentation with boilerplate information, updated mobile app name configurations, and implemented proper settings management for easy project customization.

### Vue - Node - Typescript Public (Full-Stack Website)

- **Highlights**
    - **Simplified Frontend Setup**: Established a lightweight client architecture with essential components, responsive design, and optimized build processes.

### Vue - Node - Typescript Admin (Full-Stack Website)

- **Highlights**
    - **Modern Client Boilerplate Architecture**: Created new streamlined client boilerplate with TypeScript, Vue 3, and modern tooling configuration.

## Others

### Requirement Analysis & Project Proposal

- **Highlights**
    - **LMS - Nahid’s Batch**: Meeting, analysis, and designing the final proposal with online management of the existing offline coaching platform with attendance device integration, student/guardian/admin management, and exam/marking system.
    - **Custom Online Coaching Platform**: Meeting, analysis, and designing the final proposal with granular role-based control for phase-wise implementation of the Australian home-based coaching platform.
    - **Freebling Analysis**: Planning and estimation of redesigning and extending the existing web3-focused website with a modern tech stack by following the Figma design.
    - **Bangladesh Gas Field**: Meeting, analysis, and designing the final proposal with advanced reporting and setup extension after understanding the existing manual Excel system.

### Presentation

- **Highlights**
    - **September 2024**: To BD Gas Field officials at Brahmanbaria on `Gas Production Management System - Software Solution and Implementation Proposal`.

---

# 2023: Scalable AI Platforms & Modern Mobile Development

## Major Contributions & Improvements

- **Massive Scale Achievement**: Launched AI-powered platforms serving 200k+ users with robust architecture and exceptional performance
- **Modern AI Integration Expertise**: Established leadership in real-time chat systems, streaming responses, and intelligent conversation management
- **Cross-Platform Mobile Excellence**: Delivered cutting-edge Flutter applications to both Apple App Store and Google Play Store with professional polish
- **Legacy System Modernization**: Spearheaded comprehensive modernization efforts, transforming decade-old systems into modern, maintainable architectures
- **Advanced Subscription Architecture**: Built sophisticated payment systems across web and mobile platforms with comprehensive user lifecycle management
- **Production Infrastructure Leadership**: Established robust CI/CD pipelines, push notification systems, and comprehensive admin dashboards for enterprise-grade deployment

## AI Mate & AI Seek

### App (Cross-Platform App)

- **Highlights**
    - **Core Chat Platform**: Implemented conversation history/detail, socket streaming, regenerate replies, and countdown timers with robust error handling.
    - **Subscription & Restore**: Shipped purchase/restore flows, backend sync, shared storage, and cross-device sync without registration.
    - **Firebase & Notifications**: Added messaging, device tokens, background handlers, and Remote Config-driven features.
    - **Cross-Platform Releases**: Managed Android/iOS versioning, Podfile/Gradle updates, App Store assets/docs, and OS compatibility.
    - **UX & Performance**: Deployed skeleton loaders, dark mode/theming, iconography, share/export, and file handling, plus timeouts/retries for optimization.

### Public (Full-Stack Website)

- **Highlights**
    - **Core Chat System**: Built conversation creation/resume, streaming over Socket.IO, chat history with infinite scroll, message utilities, and code snippet rendering.
    - **App–Web Account Linking**: Added app login via token, TTL verification codes, link user API, and UX updates for linked accounts.
    - **Mobile Subscriptions (Apple/Google)**: Implemented verification via App Store/Google Developer APIs, server notifications, restore flows, and subscription history/types.
    - **Formatting & Templates**: Introduced input/output formatting configs, preview types (markdown/html/xml), export options, and template-driven conversation settings (e.g., max tokens).
    - **Observability & Performance Telemetry**: Implemented execution logger, standardized OpenAI error logs, and per-request timing (requesting/processing/saving) to diagnose latency and improve reliability.
    - **Client Setup & CI/CD**: Initialized Vue client, responsive navigation, and CI/CD (S3/CloudFront, pipelines), plus server static serving iterations.

### Admin (Full-Stack Website)

- **Highlights**
    - **Platform Foundation & Schema**: Bootstrapped codebase, integrated schemas, user types, and default projections.
    - **Push Notification System (E2E)**: Implemented admin creation/mutation, queues with Redis, APNs/iOS support, and operational scripts.
    - **DevOps & Automation**: Set up Bitbucket pipelines (incl. client build), PM2 config, and streamlined deploys (SCP).
    - **Cloud Storage & Media**: Integrated AWS S3 and media APIs; added AWS setup and client support.
    - **Admin & UX Enhancements**: Designed version management (min/current), user pagination, conversation template I/O, and type sync with backend.

## PixelsCraft

### App (Cross-Platform App)

- **Highlights**
    - **Project Foundation & Core Features**: Built the initial Flutter app structure with chat functionality, conversation management, and AI integration for image generation.
    - **Firebase Integration**: Implemented comprehensive Firebase services, including messaging, analytics, remote config, and background message handling.
    - **In-App Purchase System**: Developed a complete subscription management system with purchase verification, restore functionality, and user credit tracking.
    - **UI/UX Development**: Created responsive design with tablet support, implemented chat interface, conversation history, and image gallery with pagination.
    - **Cross-Platform Optimization**: Configured Android and iOS builds, implemented platform-specific features like image downloading and sharing.

### App (Backend)

- **Highlights**
    - **Project Foundation & Initial Setup**: Established the core backend infrastructure with Node.js, Express, MongoDB, and Redis. Set up Docker containerization, PM2 process management, and initial project structure.
    - **User Management System**: Implemented comprehensive user authentication without registration, which ties to the user’s device.
    - **Database Schema Design**: Designed MongoDB schemas for users, conversations, templates, and subscription data with proper indexing and relationships.
    - **Development Environment**: Configured development tools, linting, TypeScript setup, and deployment pipeline with Bitbucket integration.

### Admin (Full-Stack Website)

- **Highlights**
    - **Push Notifications (end-to-end)**: Implemented APNs/Firebase, logging, scripts, iOS config, and CRUD UI.
    - **CI/CD & Runtime ops**: Designed Bitbucket pipelines, PM2 config, SCP deployment, pnpm upgrades.
    - **Release/Version Controls**: Managed min/current app versions via settings; schema-driven defaults; backend/FE validation; required field indicators.
    - **Storage & Media**: Integrated AWS S3 in backend; added client media file API support.
    - **User/Auth improvements**: Overhauled user types/schema, improved auth service and routing, enhanced user listing/pagination.

## FT Education

### Public (Full-Stack Website)

- **Highlights**
    - **Core Platform Development**: Built foundational education platform with user authentication, course management, and payment systems.
    - **UI/UX Implementation**: Developed responsive landing pages, navigation systems, and mobile-friendly interfaces.
    - **Payment Integration**: Implemented SSL Commerz payment gateway with confirmation workflows and refund policies.
    - **Course Management**: Created course enrollment, material access, and bundled course functionality.
    - **SMS/OTP System**: Built comprehensive SMS verification system with rate limiting and user bypass features.

### Admin (Full-Stack Website)

- **Highlights**
    - **Student Management**: Built comprehensive student list with filtering, enrollment tracking, and Facebook group approval integration.
    - **Enrollment System**: Developed enrollment list with date filters, course filtering, and detailed student information.
    - **Course Management**: Implemented course update functionality with price management and validation.
    - **Profile Management**: Added profile image upload to S3 with instructor profile enhancements.
    - **UI/UX Improvements**: Updated styling, navigation, and responsive design across the application.

## Daily Stocks

### Public (Full-Stack Website)

- **Highlights**
    - **User Experience Enhancement**: Improved landing page flow with automatic redirection for logged-in users.
    - **Visual Identity**: Updated logos, branding elements, and footer components for better brand recognition.
    - **Navigation Optimization**: Enhanced routing logic to provide seamless user experience between public and authenticated areas.

### Admin (Full-Stack Website)

- **Highlights**
    - **Production Deployment**: Enhanced PM2 configuration for better process management in production environments.
    - **Developer Branding**: Added developer attribution and branding components throughout the application.
    - **Documentation Updates**: Improved project documentation and deployment instructions.

### App (Webview App)

- **Highlights**
    - **Documentation & Repository Management**: Enhanced project documentation with comprehensive setup instructions with detailed Firebase configuration steps, and streamlined the development workflow for better team collaboration and onboarding.
    - **Codebase Maintenance**: Performed essential maintenance updates to ensure compatibility with the latest Android development practices and addressed any technical debt accumulated during the rapid development phase of 2022.
    - **Production Stability**: Focused on ensuring long-term stability and maintainability of the mobile application, addressing any production issues, and optimizing performance based on real-world usage patterns.

### Stock Puller (Backend Service)

- **Highlights**
    - **Cross-Platform Compatibility**: Enhanced the documentation with Mac-specific installation instructions, ensuring seamless setup across different development environments and improving the developer onboarding experience.
    - **Production Optimization**: Refined deployment configurations and documentation based on real-world production usage, addressing platform-specific issues and streamlining the deployment process for better operational efficiency.
    - **Maintenance & Stability**: Implemented ongoing maintenance updates and bug fixes to ensure continuous service reliability and optimal performance in production environments.
    - **Infrastructure Modernization**: Updated deployment strategies and configuration management to align with modern DevOps practices and ensure scalability for future enhancements.

## Second Line & Second Text

### App (Backend)

- **Highlights**
    - **Architecture Modernization**: Migrated entire application to Node.js version 18 with updated package dependencies and enhanced ESLint rules for better code quality.
    - **Admin-Backend Separation**: Successfully separated admin functionality from backend services, removing unnecessary client-side components and organizing API routes for better maintainability.
    - **Docker Integration**: Implemented comprehensive Docker support with proper configuration, documentation, and the ability to run backend without database dependencies.
    - **API Cleanup & Organization**: Massive refactoring effort removing deprecated v1 APIs, organizing route structures, and separating admin vs end-user API endpoints.
    - **Client-Side Removal**: Complete removal of client-side React components, bower references, and static file serving to streamline backend-only architecture.

### Admin (Full-Stack Website)

- **Highlights**
    - **Admin Architecture Separation**: Massive architectural refactoring to separate admin functionality from the main backend, including API prefix standardization (/admin) and route reorganization for better service isolation.
    - **TypeScript Migration**: Complete migration of server-side components to TypeScript, including startup files, route handlers, logger, helper utilities, and database connection modules for better type safety.
    - **Docker Integration & Infrastructure**: Implemented comprehensive Docker support with containerization, database independence options, PM2 configuration, and detailed documentation for streamlined deployment.
    - **API Cleanup & Modernization**: Extensive removal of unnecessary APIs across all modules (users, billing, messages, subscriptions, etc.), organized route structures, and eliminated deprecated endpoints for cleaner architecture.
    - **Job Scheduling Removal**: Eliminated unnecessary job scheduling services and related functionalities from the admin interface, simplifying the system architecture and reducing complexity.

## Bikribatta

### ERP (Full-Stack Website)

- **Highlights**
    - **Vue 3 Migration**: Led frontend modernization by migrating the ERP system to Vue 3 with updated ESLint configurations and development tooling.
    - **Framework Integration**: Implemented Vue.js project integration within Backbone.js framework using iframe architecture for modular ERP components.
    - **Code Quality Enhancement**: Updated ESLint rules and VSCode settings to improve code quality and development experience across the ERP codebase.
    - **Configuration Management**: Enhanced configuration management by extracting base URL data from config files for better environment handling.
    - **Development Tooling**: Streamlined CLI commands and development workflow improvements for the ERP application.

## BD Traffic Police

### Traffic Case (Cross-Platform App)

- **Highlights**
    - **Android SDK Modernization**: Updated compile SDK version, build configurations, and React Native compatibility issues to ensure compatibility with the latest Android versions and security requirements, maintaining app store compliance.
    - **Build System Enhancement**: Resolved React Native linking errors, updated package dependencies, and fixed Gradle build issues to ensure smooth compilation and deployment processes.
    - **Trial Period Management**: Updated fixed trial period dates and configurations to maintain controlled access and demo functionality for new users and testing environments.
    - **Documentation and Project Maintenance**: Updated documentation with current installation instructions and project setup guidelines, ensuring new developers can easily onboard to the project.
    - **Bundle and Asset Management**: Regenerated Android bundle files after Gradle builds, ensuring optimized app performance and proper asset inclusion for production releases.

## Boilerplate

### Mobile App (Cross-Platform App)

- **Highlights**
    - **Real-time Chat Streaming System**: Implemented comprehensive stream response functionality for conversations using socket connections, enabling real-time message delivery with proper error handling, timeout management, and retry mechanisms.
    - **In-App Purchase & Subscription Management**: Developed complete subscription system including in-app purchase integration, Firebase Remote Config for product IDs, subscription status tracking, and restore purchase functionality.
    - **Chat Application Core Features**: Built foundational chat application with conversation management, message history, regenerate response functionality, chat detail views, and proper navigation flow between different chat contexts.
    - **Firebase Integration & Push Notifications**: Integrated Firebase services, including authentication, remote configuration, push notification handling with background/foreground support, and device token management.
    - **Mobile App Optimization & Performance**: Implemented app performance improvements, including slow startup fixes, API timeout handling, connectivity checks, skeleton loading screens, error page enhancements, and Android version compatibility.

### Vue - Node - Typescript Public (Full-Stack Website)

- **Highlights**
    - **Package Management Modernization**: Migrated from Yarn to PNPM, updated Node.js versions, and streamlined dependency management.
    - **User Interface Enhancements**: Refined user profile management, improved social login user experience, and enhanced error handling.

### Vue - Node - Typescript Admin (Full-Stack Website)

- **Highlights**
    - **Backend Infrastructure Refinement**: Updated database architecture to MongoDB v6, improved server configurations, and enhanced admin authentication flows.
    - **Code Quality & DevOps**: Implemented comprehensive ESLint rules, TypeScript upgrades, automated testing pipelines, and CI/CD improvements.

## Demo

### Voice Over ChatGPT (Full-Stack Website)

- **Highlights**
    - **Platform Foundation**: Built the complete monorepo architecture with TypeScript packages, including a modular structure with proper linting, build configurations, and workspace management.
    - **ChatGPT Conversation API Integration**: Implemented comprehensive ChatGPT integration with create/resume chat functionality, history management, and intelligent response handling with configurable token limits.
    - **Lip Sync & Video Generation Service**: Developed a Python-based lip sync service integrated with Replicate API for generating synchronized video content from audio inputs, including proper configuration management and file handling.
    - **Multi-modal Conversation Support**: Added audio input processing for chat conversations with text-to-speech capabilities and intelligent language switching between English and other languages.
    - **Personalized AI Interaction**: Configured ChatGPT to act as a “friend” rather than an assistant, implemented specific question filtering and bypass mechanisms, and added contextual conversation flow management.
    - **Production Deployment Configuration**: Added process management, environment configuration examples, proper logging infrastructure, CI/CD pipeline, and necessary documentation for proper build.
    - **Mobile View Enhancements**: Implemented mobile-specific hover and click effects, repositioned mode buttons for better mobile UX, and optimized sidebar navigation for smaller screens.

## Others

### Requirement Analysis & Project Proposal

- **Highlights**
    - **CLS - Learning Management**: Meeting, R&D, and designing the final proposal, including mobile app and website for a complete learning management system with online and offline coaching support.

---

# 2022: Senior Engineering Excellence & Advanced System Architecture

## Major Contributions & Improvements

- **Professional Advancement**: Promoted to Senior Software Engineer, recognizing exceptional technical expertise and emerging leadership capabilities
- **Large-Scale Platform Success**: Achieved significant milestone serving 100k+ users while maintaining high performance and system reliability
- **Legacy System Transformation**: Led comprehensive modernization of decade-old systems, implementing modern TypeScript architectures and best practices
- **Advanced AI Integration**: Pioneered sophisticated AI integrations across multiple projects, establishing foundational expertise in intelligent system design
- **Production Mobile Excellence**: Delivered professional-grade mobile applications to both Apple App Store and Google Play Store with comprehensive features
- **Blockchain Innovation**: Pioneered NFT platform development and smart contract integration, expanding into cutting-edge Web3 technologies
- **Enterprise Testing Frameworks**: Established comprehensive testing infrastructures and quality assurance processes for enterprise-grade applications

## Daily Stocks

### Public (Full-Stack Website)

- **Highlights**
    - **Portfolio Management System**: Built complete stock portfolio tracking system with buy/sell history, weighted averages, and P&L calculations.
    - **Real-time Stock Alerts**: Implemented stock price monitoring with customizable high/low price notifications.
    - **Mobile App Integration**: Created Flutter webview compatibility with notification permissions and authentication.
    - **Vue 3 Migration**: Successfully migrated from Vue 2 to Vue 3 with Pinia state management, replacing Vuex.
    - **Tailwind CSS Integration**: Rebuilt entire UI with modern Tailwind CSS framework for better responsiveness.

### Admin (Full-Stack Website)

- **Highlights**
    - **User Management Dashboard**: Built comprehensive admin panel with user listing, filtering, and search capabilities.
    - **Settings Management**: Implemented global application settings with timezone configuration and notification schedules.
    - **Email Event Tracking**: Created an email event monitoring system to track delivery status using Mailgun API.
    - **Database Optimization**: Added pagination, sorting, and lazy loading for efficient data management.
    - **Push Notification Infrastructure**: Developed a complete push notification system with Firebase and web push integration.

### App (Webview App)

- **Highlights**
    - **Complete Android WebView Application Architecture**: Built a comprehensive Android WebView application from scratch, providing a native mobile experience with proper navigation and swipe-to-refresh functionality.
    - **Firebase Cloud Messaging Integration**: Implemented complete FCM push notification system with user-specific token management, and seamless integration with the backend API for real-time stock alerts.
    - **Advanced Error Handling & Network Management**: Developed robust error handling with custom error pages, network connectivity detection, automatic retry mechanisms, and user-friendly error dialogs with appropriate fallback strategies.
    - **Production-Ready Build System**: Configured multi-APK generation supporting multiple ABIs, code minification, and resource shrinking for optimized release builds with proper app profiling capabilities for monitoring.
    - **Google Play Store Release**: Manage Play Store release while handling different rules for terms, privacy policy, and Social authentication.

### Stock Puller (Backend Service)

- **Highlights**
    - **Stock News Scraping System**: Architected and implemented a comprehensive stock news scraping service that fetches stock news data, parsing HTML tables to extract trading codes, news titles, and publication dates with proper date range filtering.
    - **Advanced Logging Infrastructure**: Developed a robust logging system with timezone-aware logging, time-based log rotation (midnight rotation with UTC), and centralized error tracking.
    - **Production-Ready Scheduler Service**: Built a sophisticated background job scheduler using APScheduler with cron-based triggers, error handling, graceful shutdown mechanisms, and configurable interval-based stock price pulling.
    - **Containerization & DevOps Pipeline**: Established complete Docker containerization with PostgreSQL database, created Bitbucket CI/CD pipelines for automated deployment, and implemented systemd service configuration for Linux servers.
    - **Error Handling & Reliability**: Implemented comprehensive timeout handling for HTTP requests, connection error management, graceful service degradation, and automatic job queue recovery mechanisms to ensure 24/7 service availability.
    - **API Security & Rate Limiting**: Designed a token-based authentication system for API endpoints, implemented request validation with proper error responses, and established configurable rate limiting to prevent API abuse.

## Daency

### Public (Full-Stack Website)

- **Highlights**
    - **Messaging & Communication Enhancement**: Implemented unread message flagging system with message preview functionality and improved friend group messaging.
    - **Gaming Integration**: Built a comprehensive game scoring system with leaderboards, user count tracking, and game link generation for interactive learning experiences.
    - **WeChat Social Login**: Integrated WeChat authentication to expand accessibility for Chinese users.
    - **Campaign Redirection System**: Developed smart campaign routing to optimize user engagement flows.
    - **Real-time Game Analytics**: Created APIs to show live game participant counts and profile images.

### Admin (Full-Stack Website)

- **Highlights**
    - **Game Management System**: Built bulk game upload functionality, game editing capabilities, and game file management with CORS handling.
    - **CSV Upload Improvements**: Enhanced data import capabilities with better validation and error handling.
    - **Game Analytics Dashboard**: Implemented game score collection tracking and leaderboard management tools.
    - **Content Management**: Developed automated sync systems for game lists and improved file handling processes.

## Genius

### App (Backend)

- **Highlights**
    - **Conversation Platform Foundation**: Created/resumed conversations, template support with response max tokens, streaming responses, validation (length/punctuation), and bubble messaging.
    - **Subscription & Billing**: Integrated Google Play Developer API verification (timeouts, retries), managed subscription status/history, CSV purchase reporting, and RevenueCat timeout handling.
    - **Observability & Reliability**: Added execution/time profiling (OpenAI/backend), structured error logging, improved logger formatting, and robust timeout/header handling.
    - **Infrastructure & Pipelines**: PM2 configs, Bitbucket pipeline, Redis docs/config, queue/jobs improvements (push notifications, scheduling), and repo/module alias/route updates.
    - **User/Auth/Settings**: User creation/auth flows with custom errors, unique code service, default projections, settings schema defaults, device/platform fields, contact/email modules, pagination/DTOs, and trimmed payload validation.

### Admin (Full-Stack Website)

- **Highlights**
    - **Project Bootstrap & Architecture**: Initial integration from boilerplate, removal of legacy/unnecessary code, standardized package naming, and module structure setup.
    - **Storage & Media Pipeline**: Integrated AWS S3 on backend and added client-side media file API support.
    - **User & Auth Domain**: Designed user types/schema, refactored auth service, improved unique-code handling, and separated server vs client routes.
    - **Admin Settings Governance**: Added minimum/current version controls, backend/frontend validations with required indicators, and default-from-schema behavior.
    - **Push Notification System (end-to-end)**: Built admin create/edit/list, added Redis/BullMQ queues and workers, device-token ingestion, scheduling/time controls from admin, and improved logging/observability.

## Second Line & Second Text

### App (Backend)

- **Highlights**
    - **Docker Infrastructure**: Added complete Docker support with compose files, startup configurations, and debugging capabilities for containerized deployment.
    - **Spam Detection Enhancement**: Implemented advanced spam detection features with new database columns and improved user management loading states.
    - **Authentication System**: Fixed and enhanced password reset functionality from email with improved error handling and user experience.
    - **Contact System Foundation**: Built comprehensive contact management system with robust error handling, testing infrastructure using Faker and crypto libraries.
    - **Testing Framework**: Established proper testing patterns with environment variable management and comprehensive test coverage for contact functionality.
    - **Documentation & Error Handling**: Implemented systematic documentation updates and enhanced error handling mechanisms across contact-related features.

### Admin (Full-Stack Website)

- **Highlights**
    - **Project Foundation & Setup**: Established complete project infrastructure, including Docker support, admin user creation system, database startup configurations, and comprehensive linting setup for both client and server-side code.
    - **Code Quality Framework**: Implemented extensive ESLint rules, StyleLint integration, client-side linting capabilities, and established coding standards with automated fixing for improved code quality and consistency.
    - **Admin User Management System**: Built a robust admin user creation and management system with password update mechanisms, configuration-based user matching, and system settings handling for secure administrative access.
    - **TypeScript Integration**: Initiated TypeScript migration, starting with server configuration files, database connections, and application startup scripts, laying the foundation for type-safe development.
    - **Documentation & Development Workflow**: Created comprehensive documentation, including Docker setup guides, development commands, testing procedures, and established proper Git workflows with branch management strategies.

## Bikribatta

### ERP (Full-Stack Website)

- **Highlights**
    - **Project-Based ERP Architecture**: Implemented comprehensive project-wise functionality across all major ERP modules, including stock management, reporting, and financial operations.
    - **Advanced Stock Management**: Developed project-wise stock adjustment reports, product consumption tracking, and inter-project material transfer capabilities.
    - **Financial System Enhancement**: Added project tracking to payment vouchers, supplier payments, and voucher management with comprehensive project-based filtering.
    - **Comprehensive Reporting System**: Created project-wise reports for daily activities, stock analytics, receive analytics, supply ledger, and product ledger.
    - **Inventory Control Optimization**: Enhanced stock transfer functionality with project-to-project transfers, validation systems, and real-time inventory updates.

### E-Commerce (Full-Stack Website)

- **Highlights**
    - **Frontend Architecture Modernization**: Enhanced e-commerce frontend components with improved stock management interfaces and project-based filtering capabilities.
    - **Payment System Enhancement**: Integrated project-based payment processing for e-commerce orders with enhanced frontend payment workflows.
    - **Order Management Optimization**: Improved order processing system with project-wise categorization and enhanced order tracking capabilities.

### ERP (Webview App)

- **Highlights**
    - **Complete Android App Architecture**: Initialized and built a comprehensive Android app from scratch with WebView implementation for BikriBatta mobile application.
    - **UI/UX Enhancement**: Updated application icons, color schemes, spacing, and visual elements to align with BikriBatta brand identity and improve user interface consistency.
    - **Development Infrastructure**: Set up expansive project structure with Gradle configuration, ProGuard rules, and release APK management.
    - **Google Play Store Release**: Set up Google Play Store profile, managed debug and release APK for the first time.

## Boilerplate

### Vue - Node - Typescript Public (Full-Stack Website)

- **Highlights**
    - **Complete Frontend Migration to Vue 3 & Tailwind**: Migrated entire frontend from Vue 2 to Vue 3 with Tailwind CSS integration, modern responsive design, and improved component architecture.
    - **Social Authentication Integration**: Implemented Google login, social media authentication, and profile management with avatar handling.
    - **Enhanced User Experience**: Added contact forms, privacy policy pages, terms of service, and comprehensive user dashboard functionality.
    - **Security & Performance**: Implemented rate limiting for contact emails, CORS configuration, and performance optimizations.

### Vue - Node - Typescript Admin (Full-Stack Website)

- **Highlights**
    - **Comprehensive Testing Infrastructure**: Implemented unit testing, integration testing, and end-to-end testing with Jest, including mock services and database testing utilities.
    - **Advanced User Management**: Built sophisticated user list management with filtering, pagination, and admin controls for user operations.
    - **Settings & Configuration Management**: Created a centralized settings management system, allowing administrators to configure application parameters.

## Demo

### Health App (Full-Stack Website)

- **Highlights**
    - **Patient Symptom Management System**: Developed expansive patient symptom tracking system with database integration, CRUD operations (create, edit, delete), and symptom population functionality for healthcare providers.
    - **Doctor-Patient Interface**: Built patient detail viewing system for doctors with popup dialogs, patient symptom display, and role-based access control to show appropriate information based on user roles.
    - **Print & Export Functionality**: Implemented patient symptom printing capabilities with styled output, delayed window closing for proper printing, and enhanced print formatting for medical documentation.
    - **Full-Stack Patient API**: Created complete backend API infrastructure for patient management, including routes, DTOs, database models, and endpoints for patient symptom data retrieval and management.
    - **Deployment & DevOps Integration**: Added Bitbucket pipeline for CI/CD, configured backend to serve frontend files, implemented route handling for single-page application deployment, and enhanced logo/branding updates.
    - **Authentication & User Management**: Implemented user registration system with email verification, HTML email templates, role-based access control, and admin/doctor role differentiation with appropriate redirects.

## Various

### R&D: NFT Starter (Blockchain App)

- **Highlights**
    - **TypeScript Migration & Architecture Modernization**: Led a complete project transformation from JavaScript to TypeScript, implementing proper ESLint configuration, TypeScript config, and modern development tools.
    - **NFT Metadata & Token Management System**: Developed a comprehensive NFT metadata management system by creating structured example tokens, organizing metadata files into a dedicated tokens directory, and implementing proper IPFS integration for decentralized storage with Pinata support.
    - **Multi-Network Blockchain Integration**: Configured robust support for multiple Ethereum networks (mainnet, Ropsten, Goerli, Rinkeby) with proper environment variable management, Alchemy API integration, and comprehensive documentation for different testnets and deployment strategies.
    - **Developer Experience & Documentation Enhancement**: Created an extensive document covering the complete NFT development lifecycle, from smart contract deployment to minting processes, including third-party integrations, wallet setup instructions, and network-specific scanner links for transaction monitoring.
    - **Smart Contract Development & Deployment Pipeline**: Built a complete Hardhat-based development environment with automated deployment scripts and configuration management, establishing a solid foundation for NFT development workflows.

### Debugging: Lucky Chicken (Full-Stack Website)

- **Highlights**
    - **Full-Stack Web Application Architecture**: Quickly grasped the full-stack equipment rental management system with multi-tenant architecture supporting both cooperative (coop) and tenant-specific operations, which has 25+ backend modules and no type support in the codebase.
    - **Logging Implementation**: Added detailed logging for database connection states, server startup, and API request failures to track server health.
    - **Production Environment Analysis**: Isolated root causes by differentiating between production/development environments and database/api request load under pressure.
    - **Improvement Suggestion & Examples**: Provided improvement suggestions by implementing multiple sample api and functionality handling that can sustain under heavy load.

## Others

### Requirement Analysis & Project Proposal

- **Highlights**
    - **My Moves Matter**: Estimation of health app with full-stack admin website where user can track his medication schedule, keep journals and so on.

### Presentation

- **Highlights**
    - **June 2022**: Tech session on [Tailwind CSS - Modern CSS Framework](https://docs.google.com/presentation/d/1AI80HqqOda2c7xE6h6_qCE8ik9ruGnpXc_kkrmRD2Qs/edit?usp=sharing).

---

# 2021: Financial Platforms & Real-Time Collaboration Systems

## Major Contributions & Improvements

- **Comprehensive Stock Monitoring Platform**: Launched Daily Stocks as a full-scale financial platform with sophisticated portfolio management and real-time market data integration
- **Advanced Push Notification Architecture**: Implemented comprehensive notification systems for real-time market alerts and user engagement
- **Real-Time Collaboration Innovation**: Advanced Daency platform with enhanced social features, AI-powered scoring systems, and seamless video collaboration
- **Social Authentication Excellence**: Integrated advanced social authentication systems with comprehensive profile management and cross-platform synchronization
- **Modern Frontend Architecture**: Established robust boilerplate architectures and adopted cutting-edge frontend frameworks for scalable development
- **Educational Gaming Integration**: Pioneered AI-powered game scoring systems and interactive learning experiences within collaborative platforms

## Daily Stocks

### Public (Full-Stack Website)

- **Highlights**
    - **Frontend Architecture**: Implemented Vue as the primary frontend framework.
    - **User Registration System**: Created user signup/login functionality with email verification.
    - **Responsive Design**: Built mobile-first responsive layouts for cross-device compatibility.
    - **Navigation System**: Developed a user-friendly navigation system with a proper routing structure.
    - **Email Service Integration**: Set up HTML email templates for user communication.

### Admin (Full-Stack Website)

- **Highlights**
    - **Project Foundation**: Established the complete monorepo architecture with Vue 3 frontend and Express backend setup.
    - **Development Infrastructure**: Set up TypeScript configuration, ESLint rules, and build pipeline for scalable development.
    - **Docker Integration**: Implemented containerization with Docker Compose for streamlined deployment and development.
    - **Authentication System**: Built user authentication framework with JWT tokens and password hashing.
    - **Code Quality Standards**: Established linting standards, prettier configuration, and package management with proper versioning.

## Daency

### Public (Full-Stack Website)

- **Highlights**
    - **User Profile Enhancement**: Added comprehensive bio sections, social media links integration, and avatar click popups for better user interaction.
    - **Elfsight Widget Integration**: Implemented social proof widgets across game lists, activities, and class pages to boost engagement.
    - **AI Game Scoring**: Integrated AI-powered game scoring system visible in user activity feeds.
    - **Agora SDK Upgrade**: Enhanced video calling capabilities with improved performance and reliability.
    - **Second Rotation Video**: Implemented advanced video rotation and port handling for a better mobile experience.

### Admin (Full-Stack Website)

- **Highlights**
    - **Campaign Management for Games**: Built admin tools to manage game-specific campaigns and promotional content.
    - **User Information Backend**: Developed expansive user data management system with enhanced profile fields.
    - **Leaderboard Administration**: Created admin controls for game leaderboards and scoring systems.
    - **Widget Configuration**: Built backend systems to manage Elfsight widgets across different platform sections.
    - **Payment Management**: Integrated Stripe payment management system to create dynamic pricing from the admin dashboard with coupon features.

### Game (Frontend)

- **Highlights**
    - **Game Authentication Integration**: Built seamless login system with visual effects and popup management.
    - **Score Posting System**: Implemented real-time score submission with backend integration.
    - **Cross-Domain Communication**: Built robust connection between the game UI and the main classroom by developing secure authentication token sharing.
    - **User Experience Enhancements**: Added loading visual effects and improved game interaction flows.
    - **Code Optimization**: Removed unnecessary files, updated build processes, and improved project structure.

## Boilerplate

### Vue - Node - Typescript Admin (Full-Stack Website)

- **Highlights**
    - **Full-Stack Admin Infrastructure Setup**: Established complete backend infrastructure with MongoDB integration, authentication controllers, user management, and admin dashboard foundation.
    - **Backend Architecture & Services**: Built comprehensive server-side architecture with authentication services, file handling, email services, and database schema design.

### Vue - Node - Typescript Public (Full-Stack Website)

- **Highlights**
    - **Frontend Foundation with Vue.js**: Set up initial Vue.js frontend with Vite configuration, component architecture, and modern build tooling.
    - **User Authentication System**: Implemented complete user registration, login, email verification, and password recovery workflows.

---

# 2020: Advanced Mobile Systems & E-Commerce Innovation

## Major Contributions & Improvements

- **Advanced Geolocation & AI Integration**: Scaled mobile applications with sophisticated GPS tracking, AI-powered vehicle recognition, and automated SMS notification systems
- **Robust Backend Architecture**: Strengthened traffic management systems with comprehensive case tracking, officer assignment, and real-time data synchronization
- **E-Commerce Platform Excellence**: Expanded commercial functionality with advanced payment gateway integration, cart management, and order processing systems
- **Pandemic-Era Innovation**: Pioneered real-time video collaboration platforms enabling seamless remote learning and social interaction during global challenges
- **Offline-First Architecture**: Enhanced applications with sophisticated synchronization mechanisms and robust offline capabilities for mission-critical systems
- **SEO & Analytics Leadership**: Established comprehensive search engine optimization and analytics frameworks for enhanced discoverability and user insights

## BD Traffic Police

### Traffic Case (Cross-Platform App)

- **Highlights**
    - **Backend Integration and Server Migration**: Successfully migrated authentication from the local system to dev server, removing over 1,000 lines of legacy package management code and streamlining the application architecture.
    - **Geolocation and Vision Integration**: Implemented expansive location and vehicle tracking system by automatic GPS coordinate capture and license number detection from image.
    - **SMS Notification System**: Developed automated SMS sending functionality on case confirmation, enhancing communication between traffic authorities and violators for improved case processing workflow.
    - **Release Build Optimization**: Created production-ready APK builds with architecture-specific optimizations, universal APK support, and proper release configurations for Google Play Store deployment.
    - **Error Handling and User Experience**: Enhanced error notification systems, empty date handling, and UI improvements, including yellow box disabling for better user experience and application stability.

### Traffic Case (Backend + Admin Website)

- **Highlights**
    - **Traffic Case Management System**: Developed complete traffic case entry backend with comprehensive case tracking, including accused person details, vehicle information, driving license integration, and geolocation support.
    - **Mobile App Integration**: Created login endpoints and API integration specifically for traffic mobile applications, enabling field officers to access the system through mobile devices for real-time case entry and management.
    - **Database Integration and API Development**: Built complete backend infrastructure with models, controllers, and routes for traffic case management, integrating driving license and vehicle registration systems for automated data population.
    - **Officer Case Assignment**: Built a role-based case assignment system allowing traffic cases to be assigned to specific officers with proper authorization and tracking capabilities.
    - **SMS-based Case Query System**: Developed mobile SMS integration allowing citizens to query case information by sending text messages, with automated responses containing case details and status updates.
    - **Case Reporting and Analytics**: Implemented daily case report generation functionality, allowing traffic departments to get summaries of cases entered on specific dates for administrative reporting purposes.

### Traffic Accident (Full-Stack Website)

- **Highlights**
    - **Accident Report Preview System**: Implemented preview functionality for accident reports with formatted templates, allowing officers to review and verify accident data before final submission to authorities.
    - **Accident Analytics and Reporting**: Built sophisticated accident summary and statistics system with statistical summaries and geographical breakdown.
    - **Vehicle Confiscation Tracking**: Added vehicle database to track vehicle confiscation statistics in accident reports.
    - **Accident Entry Extensions**: Enhanced accident entry forms with improved validation, CSS optimization, responsive UI, and better user experience.
    - **Interactive Accident Reporting**: Implemented comprehensive accident reporting system with statistical summaries and geographical breakdown.

## Bikribatta

### ERP (Full-Stack Website)

- **Highlights**
    - **Payment Gateway Integration**: Implemented online payment system with session management, payment confirmation, and automatic voucher generation.
    - **Multi-Language Support**: Developed comprehensive internationalization (i18n) framework with Bangla language support for company-specific localization.
    - **Advanced ERP Reporting**: Created dynamic table reporting system with configurable settings, JSON-based report generation, and CSV export capabilities.
    - **Barcode Management System**: Built product barcode generation with customizable settings, multiple format support, and company-specific configurations.
    - **Customer Relationship Management**: Enhanced customer management with SMS integration, template systems, message tracking, and mobile number validation.
    - **HR/Payroll System**: Implemented company-wide HRM and payroll functionality with sms/slack notifications, Google Calendar integration and salary management.

### E-Commerce (Full-Stack Website)

- **Highlights**
    - **Payment Gateway Integration**: Implemented complete online payment system with session key management, payment confirmation, redirect URLs, and automatic collection entry for paid orders.
    - **Advanced Cart & Checkout Management**: Built sophisticated cart functionality, including price calculations, VAT display, delivery charges, shipping address, and easy checkout.
    - **Customer Management Enhancement**: Implemented e-commerce customer support, mobile number validation, automatic customer creation, and customer-specific cart handling.
    - **Order Processing System**: Created complete order management system with order details display, status tracking, payment type filtering, and order confirmation workflows.
    - **Product Variant Support**: Added complete product variant management for e-commerce with available quantity tracking and variant-specific pricing.

### Offline (Software)

- **Highlights**
    - **Synchronization Architecture Enhancement**: Implemented advanced sync mechanisms for collection data after sale creation with improved data consistency.
    - **Image Processing Pipeline**: Created sophisticated image upload and processing systems with duplicate detection and error handling.
    - **Hardware Authentication Framework**: Enhanced offline hardware validation system with multi-level authentication protocols.
    - **Data Import/Export Optimization**: Improved bulk upload processes for product catalogs with image support, enhanced error reporting, and validation.
    - **Offline Sales Reporting**: Developed comprehensive offline sales analytics with status tracking and performance metrics.

### Promotional (Static Website)

- **Highlights**
    - **SEO and Metadata Enhancement**: Implemented comprehensive SEO improvements, including updated meta tags, Open Graph properties, and structured data for better search engine visibility and social media sharing.
    - **Customer Feedback Integration**: Developed and implemented a customer feedback system, replacing the previous SoftExpo section, including video pop-up functionality with enhanced user engagement features.
    - **Visual Asset Management**: Added preview images, play buttons, and customer feedback media assets to improve the website’s visual appeal and user interaction capabilities.
    - **UI/UX Enhancement**: Redesigned the website layout with improved CSS styling, responsive design updates, and better visual hierarchy to enhance user experience across different devices.

## Daency

### Public (Full-Stack Website)

- **Highlights**
    - **Advanced Video Controls**: Implemented an expansive video player with speed control, volume management, section jumping, and progress tracking.
    - **Real-time Classroom Experience**: Built synchronized video watching with live participant indicators and social interaction features.
    - **Class Scheduling & Access**: Developed student scheduling system with access code verification and upcoming class notifications.
    - **Responsive Classroom UI**: Optimized classroom interface for mobile devices with touch-friendly controls and adaptive layouts.
    - **Social Authentication**: Integrated Google and Facebook login with profile image synchronization.

### Admin (Full-Stack Website)

- **Highlights**
    - **Class Category Management**: Built comprehensive category and tagging system with validation and bulk operations.
    - **Advanced Class Filtering**: Implemented multi-criteria filtering system (paid/free, favorites, categories) with persistent URL states.
    - **Video Content Management**: Created video section management tools with thumbnail generation and AWS S3 integration.
    - **Analytics & Reporting**: Built class engagement tracking and user activity monitoring systems.
    - **Content Upload System**: Implemented drag-and-drop video and image upload with progress tracking and validation.

## Boilerplate

### Android Starter Kit (Android App)

- **Highlights**
    - **TypeScript Integration Architecture**: Implemented comprehensive TypeScript integration into the Android starter kit, modernizing the development stack with type safety and enhanced developer experience.
    - **Live Update System Development**: Developed live update functionality for the Android application, enabling real-time content updates and dynamic feature deployment without app store releases.
    - **Project Architecture Refinement**: Applied minor fixes and optimizations to improve overall project stability and performance following the TypeScript migration.

---

# 2019: Foundation Building & System Architecture Excellence

## Major Contributions & Improvements

- **Mobile Development Foundation**: Established core expertise in cross-platform mobile application development with React Native and comprehensive system architecture
- **Government Solution Leadership**: Delivered comprehensive traffic management solutions for Bangladesh Traffic Police with advanced case tracking and officer integration
- **Legacy ERP Modernization**: Pioneered modernization of complex legacy ERP systems, implementing scalable architectures and modern development practices
- **Real-Time System Architecture**: Built sophisticated applications with real-time capabilities, offline synchronization, and robust data persistence mechanisms
- **E-Commerce Platform Innovation**: Made significant contributions to e-commerce development with advanced product management, payment processing, and inventory systems
- **Reusable Architecture Patterns**: Created foundational boilerplate architectures and development patterns that became standard foundations for future enterprise projects

## BD Traffic Police

### Traffic Case (Cross-Platform App)

- **Highlights**
    - **Case Management System Development**: Built comprehensive case entry functionality with driver negative point tracking, total fine calculations, and appearance date management for traffic violation cases.
    - **Registration and License Integration**: Implemented driving license entry and registration systems with auto-population features from inquiry data, streamlining data entry processes for traffic officers.
    - **User Interface Enhancement**: Developed home search functionality with registration buttons, table view improvements, and case inquiry menu system for better user navigation and data visualization.
    - **Trial Period Implementation**: Added demo trial period functionality with expiration date management, ensuring controlled access to the application features.
    - **Case Details and Navigation**: Implemented case detail viewing system where users can select case IDs from tables to view comprehensive case information, improving case tracking workflow.

### Traffic Accident (Full-Stack Website)

- **Highlights**
    - **Accident Entry Management**: Built frontend and backend infrastructure for accident data collection, including image upload functionality for accident documentation.
    - **Officer Integration**: Developed officer details integration in accident entry forms with officer ID-based lookup system.
    - **Accident Report Generation**: Created accident report preview templates and selection forms for generating various accident reports.
    - **Language Localization**: Implemented multi-lingual support for Bengali users.

## Bikribatta

### ERP (Full-Stack Website)

- **Highlights**
    - **Product Variant Management**: Developed comprehensive product variant system with CSV upload, filtering, and inventory tracking capabilities.
    - **Financial Accounting Enhancement**: Implemented trial balance, income statement, balance sheet reports with account opening balance management.
    - **Advanced Inventory Features**: Created product ledger, supplier ledger, sales order tracing, and comprehensive stock reporting with date filtering and analytics.
    - **Attendance Management System**: Built complete HR attendance tracking system with IP address validation, remote login controls, and comprehensive reporting.
    - **Gross Profit Analytics**: Developed detailed gross profit reporting Cost of Goods Sold (COGS) analysis for business intelligence.
    - **Dashboard Analytics**: Created comprehensive dashboard with top customers, product performance metrics, and real-time business KPIs.
    - **Accounting System Enhancement**: Developed voucher management system with automatic generation, cancellation workflows, and company-specific templates.
    - **User Permission Management**: Built granular permission system for different user roles with menu and action-based access control.

### E-Commerce (Full-Stack Website)

- **Highlights**
    - **Complete E-commerce Foundation**: Built the entire e-commerce platform from scratch, including frontend architecture, backend API integration, and database schema design.
    - **Product Catalog System**: Developed comprehensive product catalog with filtering, search functionality, pagination, image galleries, and product detail pages with zoom effects.
    - **Shopping Cart Implementation**: Created full shopping cart functionality with add/remove items, quantity management, cart persistence, and cart detail views.
    - **Multi-level Navigation**: Implemented sophisticated menu system with categories, subcategories, quick catalog, and breadcrumb navigation.
    - **Order Management Foundation**: Built order processing system with order validation, email notifications, SMS integration, and order history tracking.
    - **Promotional Features**: Developed dynamic image sliders, promotional item displays, featured products, marketing content management, and different theme outlooks.
    - **Mobile Responsiveness**: Created a mobile-optimized e-commerce experience with touch navigation, responsive layouts, and mobile-specific styling.

### Offline (Software)

- **Highlights**
    - **Complete Offline Application Architecture**: Built entire offline inventory management system using Electron framework with NeDB local database.
    - **Advanced Synchronization System**: Implemented bidirectional data sync between offline app and server with conflict resolution and retry mechanisms.
    - **Hardware Registration & Authentication**: Developed comprehensive hardware verification system with unique device identification and access control.
    - **Offline Sales Management**: Created complete offline point-of-sale system with quick sales, collection management, and receipt printing.
    - **Local Database Implementation**: Integrated NeDB for local data storage with models for customers, products, sales, and collections.
    - **Real-time Data Upload/Download**: Built automated sync modules for seamless data exchange between offline and online systems.

## Boilerplate

### Android Starter Kit (Android App)

- **Highlights**
    - **Authentication System Enhancement**: Implemented logout menu functionality and improved authentication error handling with proper error state clearing for better user experience.
    - **React Native Framework Modernization**: Updated Flow configuration to the latest version and updated the application bundles to ensure compatibility with the latest React Native standards.
    - **Initial Project Architecture**: Designed the project architecture with teammates to support the latest tools and approach for a modern mobile app boilerplate.

## Various

### Cleaning: Client Portfolio (WordPress Website)

- **Highlights**
    - **Website Architecture**: Easily grasped the WordPress Portfolio website architecture and designed a modification plan.
    - **Migration to Static Website**: Removed WordPress-related code from the zipped version of the WordPress website to migrate it to a simple static HTML/JS website.
    - **Navigation Update**: Dynamically handled tricky navigation without duplicating related code.

---

# Evolution Summary

### **2019-2020**: Foundation & Innovation
- Mobile development foundations and government solutions
- E-commerce platform innovation and real-time system architecture
- Pandemic-era collaboration platform development

### **2021-2022**: Scale & Technical Excellence
- Financial platforms and modern frontend architecture establishment
- **Promoted to Senior Software Engineer** - serving 100k+ users
- Advanced AI integration and blockchain innovation

### **2023-2024**: Leadership & Enterprise Solutions
- Massive scale platforms serving 200k+ users
- **Promoted to Lead Software Engineer** - team leadership and mentorship
- Enterprise AI systems and multi-company SaaS architecture

### **2025**: Strategic Technical Leadership
- Cutting-edge AI integration with real-time capabilities
- Zero-downtime system migrations and enterprise-grade solutions
- Strategic mentorship and cross-functional team leadership

### **2026**: Product Scale-Up & Multi-Stream Delivery
- Multi-stream delivery across a school-management product, a platform transition and new client work
- Payments, billing and usage insights at scale, with multi-node deployments
- AI-assisted engineering with automated QA and security hardening

### **Core Growth Trajectory**
- **Technical Evolution**: Foundation building → Enterprise architecture → AI innovation
- **Scale Impact**: Small projects → 100k users → 200k+ user platforms
- **Career Progression**: Software Engineer → Senior → Lead Engineer
- **Leadership Development**: Individual contributor → Technical mentor → Strategic advisor