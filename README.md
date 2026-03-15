# SyncRanker AI
**[Visit the Live App at SyncRanker.com](https://syncranker.com)**

An AI-powered SEO automation platform, content writer, and localized business page builder.

## Overview

SyncRanker is a proprietary SaaS platform designed to automate and scale search engine optimization. It connects directly to a user's WordPress site via a secure custom plugin, enabling one-click publishing of AI-generated articles.

The core of the platform is a sophisticated content generation engine that leverages Google's Gemini models. Prompts are engineered to produce long-form (2,000+ words), SEO-optimized content that is stylistically crafted to bypass common AI detection tools. The system also integrates local SEO context, Google Search Console data, and dynamic internal linking to create content that is not only well-written but also strategically sound.

## Key Features

*   **Automated WordPress Publishing:** Securely connects to WordPress using Application Passwords for one-click article publishing, streamlining the content pipeline.
*   **AI Undetectable Content Generation:** Utilizes advanced prompt engineering with specific rules for "burstiness" and "perplexity" to create content that reads naturally and avoids AI detection.
*   **Integrated Designer & CV Builder:** Includes specialized modules for generating visual assets and professional resumes, extending the platform's utility beyond just blog content.
*   **Google Search Console Integration:** Leverages GSC data to inform content strategy and optimize for relevant keywords and topics.
*   **Automated GST-Compliant Billing:** A complete subscription and credit system built with Razorpay, handling order creation, payment verification, and automated invoicing with GST compliance for the Indian market.

## Tech Stack

The platform is built on a modern, scalable, and secure serverless architecture.

*   **Frontend:**
    ```
    - React (Vite)
    - TypeScript
    - Tailwind CSS
    ```

*   **Backend:**
    ```
    - Firebase (Authentication, Firestore, Cloud Functions for Firebase)
    - Node.js
    ```

*   **AI & Integrations:**
    ```
    - Google AI: Gemini 2.5 Flash (for advanced content and image generation)
    - Pollinations.ai: For alternative AI image generation
    - Google Search Console API: For SEO data integration
    - Razorpay: For payment processing and subscriptions
    - Resend: For transactional emails (e.g., payment receipts)
    ```

## Architecture Highlights

SyncRanker's architecture is designed to protect its core intellectual property—the AI prompts and business logic—while delivering a seamless user experience.

*   **Serverless Backend:** All business logic, API key management, and proprietary prompts are encapsulated within Firebase Cloud Functions. This ensures that sensitive information is never exposed to the client-side.

*   **Secure API Calls:** The frontend authenticates users via Firebase Authentication. The resulting JWT is used to authorize all backend requests, including payment processing and AI content generation, ensuring that only authenticated and subscribed users can access paid features.

*   **Credit-Based Economy:** The system uses a transactional credit model managed in Firestore. Secure Cloud Functions handle the deduction of credits for each AI-powered action, preventing client-side manipulation.

## Live Demo & Access
The platform is currently live and operating in a closed beta/production environment. 
🌐 **Website:** [syncranker.com](https://syncranker.com)

This `README.md` provides a clear and professional summary of your project's technical and functional aspects, perfect for a portfolio or for onboarding future collaborators.
