# Lightweight Hybrid WAF for Low-Latency SQLi and XSS Detection

**Course:** IDB30102 - Research Methodology (BCSS)  
**Group:** Group J (Website Security)  
**Semester:** October 2026  

## Group Members
| No. | Name | Student ID | Role |
| :-: | :--- | :--- | :--- |
| 1 | Muhammad Ariff Imran bin Jahrin | 52215125156 | Chapter 1 & README |
| 2 | Muhammad Firdaus bin Jaafar | 52215125463 | Chapter 2 & Literature Review |
| 3 | Muhammad Farhan bin Zulita@Zunata | 52215125250 | Chapter 3 (Part A), Architecture & Code |
| 4 | Izaaz Muqriz bin Mohammad | 52215125563 | Chapter 3 (Part B), Data & Evaluation |

## Project Overview
This repository supports our Research Proposal for a **Lightweight Hybrid Web Application Firewall (WAF)** combining OWASP ModSecurity with lightweight Machine Learning (Random Forest/LightGBM) to detect SQL Injection (SQLi) and Cross-Site Scripting (XSS) attacks with low latency.

## Research Aim & Objectives
* **RO1:** To analyze existing SQLi, XSS, and WAF detection techniques and identify performance/latency gaps.
* **RO2:** To design and develop a lightweight hybrid WAF architecture integrating ModSecurity CRS with a fast ML classifier.
* **RO3:** To evaluate the proposed system's detection accuracy, false positive rate, and processing latency against standalone ModSecurity.

## Mapping Technical Work to Research Objectives
| Objective | Supporting Component | GitHub Location |
| :---: | :--- | :--- |
| RO1 | Literature review & 49-paper SLR analysis | `01_Research_Papers/`, `02_Literature_Review/` |
| RO2 | Hybrid WAF architecture, flowchart & PoC scripts | `03_Architecture_and_Flowchart/`, `04_Source_Code/` |
| RO3 | Sample SQLi/XSS payloads, expected metrics & outputs | `05_Data_or_Sample_Input/`, `06_Results_or_Expected_Output/` |

## Repository Structure
* `01_Research_Papers/` - Summary metadata and links/DOIs of 49 reviewed IEEE Xplore papers.
* `02_Literature_Review/` - Thematic analysis table and research gap summary.
* `03_Architecture_and_Flowchart/` - System architecture diagram and processing flowchart.
* `04_Source_Code/` - Preliminary Python ML/preprocessing scripts and ModSecurity config samples.
* `05_Data_or_Sample_Input/` - Sample HTTP/SQLi/XSS payloads and public dataset references.
* `06_Results_or_Expected_Output/` - Expected evaluation metrics, tables, and benchmark targets.
* `07_References/` - Complete APA 7th reference list.
