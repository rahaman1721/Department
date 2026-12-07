<div align="center">
  <img src="assets/animated-banner.svg" width="100%" alt="Anna University ECE Official Portal" />
</div>

# ECE Department Official Website — Design & Architecture

[![Anna University](https://img.shields.io/badge/Anna_University-Department_of_ECE-2563EB?style=for-the-badge)](https://www.annauniv.edu)
[![Design System](https://img.shields.io/badge/Design_System-Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)](https://figma.com)
[![Award](https://img.shields.io/badge/Recognition-1st_Prize_Official_Template-10B981?style=for-the-badge)]()

## Overview

Official web portal and information architecture designed for the **Department of Electronics and Communication Engineering (ECE), Anna University**. The platform serves undergraduate and postgraduate students, faculty members, researchers, and prospective applicants with a structured, modern, and WCAG-accessible digital presence.

> 📹 **Walkthrough Demo Included**: [**Watch Department Website Demo**](Website/department%20website.mp4)

---

## 🏛️ Information Architecture & Portal Hierarchy

```mermaid
flowchart TD
    Discovery["Stakeholder Discovery (Faculty, HOD & Students)"] --> IA["Unified ECE Information Architecture"]

    IA --> Academic["Academic Hub (Regulation Syllabi, Timetables, Exam Schedules)"]
    IA --> Faculty["Faculty & Research Directory (Profiles, Publications, Domains)"]
    IA --> Labs["Advanced Laboratories (VLSI, DSP, Microwave, Embedded Systems)"]
    IA --> Notices["Real-Time Notice Board (Circulars, Symposiums, Placements)"]

    Figma["Figma 12-Col Design System (WCAG 2.1 AA)"] --> Academic
    Figma --> Faculty
    Figma --> Labs
    Figma --> Notices
```

---

## 👨‍💻 My Role & Key Contributions

As the **Design Lead and Frontend Architect**:
- **Stakeholder Discovery:** Conducted interviews with faculty, department heads, and students to map academic workflows and eliminate fragmented information silos.
- **Information Architecture:** Re-engineered the portal hierarchy to organize syllabus downloads, exam schedules, faculty research profiles, lab facilities, and circulars.
- **Design System:** Developed a scalable Figma component library matching university guidelines, complete with typography tokens, accessible color palettes (WCAG 2.1 AA compliant), and responsive breakpoints.
- **High-Fidelity Prototyping:** Built interactive prototypes demonstrating navigation menus, student portal routing, and department event calendars.
- **Official Adoption:** The design system won **1st Prize** and was adopted as the department's official website template.

---

## ✨ Key Modules & Features

- **Academic Hub:** Direct access to regulation syllabi, academic calendars, course schedules, and examination timetables.
- **Faculty & Research Directory:** Detailed faculty profiles, specialized research domains, international journal publications, and laboratory oversight.
- **Laboratories & Infrastructure:** Virtual showcases of advanced VLSI, DSP, Microwave, and Embedded Systems laboratories.
- **Announcements & Notifications:** Real-time notice board for circulars, symposiums, guest lectures, and placement drives.
- **Mobile-First Responsive Layout:** Fluid layouts ensuring seamless reading on smartphones, tablets, laptops, and campus desktop monitors.

---

## 📐 Design Specifications

| Category | Specification |
|:--|:--|
| **Design Tool** | Figma, Adobe Illustrator |
| **Typography** | Modern Sans-Serif with strict typographic hierarchy |
| **Grid System** | 12-column desktop grid / 4-column mobile grid (8pt spacing system) |
| **Accessibility** | WCAG 2.1 AA Compliant color contrast ratios |
| **Assets** | Interactive walkthrough demo included in `Website/` directory |

---

**Obaidhur Rahaman** | [rahaman1721.framer.website](https://rahaman1721.framer.website) | [LinkedIn](https://www.linkedin.com/in/obaidhur-rahaman-1721z) | [GitHub](https://github.com/rahaman1721)
