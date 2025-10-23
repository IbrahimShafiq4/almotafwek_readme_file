# 🧩 Project TODO – Al-Motafwek Platform

This document outlines the key tasks and priorities for enhancing and finalizing the **Al-Motafwek** multi-portal (Teacher, Student, Parent) web application.

---

## 🌐 General (Website-Wide)

### 🔤 Language & Translation
- [ ] Verify and finalize translations for **Teacher**, **Student**, and **Parent** portals.
- [ ] Ensure language switching (RTL/LTR) works correctly.
- [ ] Review and clean up translation keys.
- [ ] Add fallback for missing translation strings.

### 🔒 Security Enhancements
- [ ] Implement authentication & authorization guards for all routes.
- [ ] Secure APIs using **role-based access control**.
- [ ] Sanitize all inputs to prevent **XSS** and **SQL injection**.
- [ ] Add **CSRF protection** and strict **Content Security Policy**.
- [ ] Validate file uploads (allowed types, max size).
- [ ] Ensure secure **WebRTC signaling** over HTTPS/WSS.

### 🔍 SEO Improvements
- [ ] Add meta tags: `title`, `description`, `keywords`, `og:*`.
- [ ] Implement **schema.org structured data**.
- [ ] Optimize images (lazy loading, `alt` tags).
- [ ] Improve URL structure and update `sitemap.xml`.
- [ ] Audit with **Lighthouse** (performance, SEO, accessibility).

### ⚙️ Code Cleanup & Optimization
- [ ] Review and remove unused imports, variables, and components.
- [ ] Delete old assets, redundant SCSS, and unused files.
- [ ] Optimize change detection and component lifecycle hooks.
- [ ] Refactor repetitive logic into shared services.
- [ ] Centralize and standardize SCSS variables and mixins.
- [ ] Modularize shared utilities and common components.

---

## 🧑‍🏫 Teacher Portal

### 🧭 General Enhancements
- [ ] Verify translations and portal navigation.
- [ ] Ensure access control and session management.

### 🧮 Exam Management
- [ ] Design UI for **creating/editing exams**.
- [ ] Implement exam save/update logic (API integration).
- [ ] Support multiple question types (MCQ, T/F, Essay).
- [ ] Add **exam preview** mode before publishing.
- [ ] Control student exam visibility and permissions.

### 🧑‍🏫 Online Lectures
- [ ] Implement scheduling and live lecture management UI.
- [ ] Update schedule logic for dynamically adding new lectures.
- [ ] Integrate **WebRTC** for live meetings (unique session per lecture).
- [ ] Add interactive features:
  - [ ] ✏️ Pen/drawing tool
  - [ ] ✋ Raise hand
  - [ ] 🎙️ Mic toggle
  - [ ] 🎥 Camera toggle
  - [ ] 💬 Chat system
- [ ] Handle join requests (approve/reject student entry).
- [ ] Track and save attendance data for each session.

---

## 🧑‍🎓 Student Portal

### 🧭 General Enhancements
- [ ] Verify translations and RTL/LTR layout.
- [ ] Secure student portal routes and restrict unauthorized access.

### 🧪 Exam Handling
- [ ] Implement exam entry request system.
- [ ] Build UI for solving exams (questions, timer, submission).
- [ ] Add answer validation and submission logic.
- [ ] Save results and notify teacher.
- [ ] Add anti-cheating mechanisms:
  - [ ] Disable copy/paste
  - [ ] Detect tab switching or window blur

### 🧑‍🏫 Online Lecture Participation
- [ ] Implement secure joining for live WebRTC meetings.
- [ ] Add mic/camera toggle, raise hand, and chat features.
- [ ] Display participant list and active speaker.
- [ ] Notify students when teacher accepts/rejects their join request.

---

## 👨‍👩 Parent Portal

### 🧭 General Enhancements
- [ ] Verify translations and layout consistency.
- [ ] Display student performance, attendance, and schedule.
- [ ] Ensure proper access control and visibility filtering.

---

## 🎥 WebRTC System (Core)

### 🏗️ Setup
- [ ] Integrate **signaling server** (Socket.io / WebSocket).
- [ ] Manage **peer connections** and **media streams**.
- [ ] Handle dynamic user join/leave events.

### ⚙️ Features
- [ ] Implement:
  - [ ] Drawing/Pen tool
  - [ ] Raise hand
  - [ ] Mic/Camera toggles
  - [ ] Chat system (private/public)
  - [ ] Screen sharing
  - [ ] Session recording
- [ ] Handle network disconnects and auto-reconnects.

### 🔒 Security
- [ ] Encrypt all media and signaling data.
- [ ] Restrict room access to authenticated users.
- [ ] Log meeting events for debugging and monitoring.

---

## 🧹 Final Polishing

- [ ] Test all portals (Teacher, Student, Parent) for functionality and language.
- [ ] Perform full **QA and UX testing**.
- [ ] Optimize lazy loading and code splitting.
- [ ] Reduce bundle size and eliminate redundant dependencies.
-
