# H2Organize

User Experience Design for Rural Drinking Water Committee Management.

## Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1. Problem](#11-problem)
  - [1.2. Solution](#12-solution)
  - [1.3. Team and Roles](#13-team-and-roles)
- [2. Strategy and Scope](#2-strategy-and-scope)
  - [2.1. UX Personas](#21-ux-personas)
  - [2.2. Value Proposition Canvas](#22-value-proposition-canvas)
  - [2.3. Customer Journey Map](#23-customer-journey-map)
  - [2.4. Benchmarking](#24-benchmarking)
- [3. Structure](#3-structure)
  - [3.1. Navigation Flow](#31-navigation-flow)
- [4. Layer Skeleton](#4-layer-skeleton)
  - [4.1 Main Dashboard](#41-main-dashboard)
  - [4.2 Member Directory](#42-member-directory)
  - [4.3 Meter Readings](#43-meter-readings)
  - [4.4 Billing and Collections](#44-billing-and-collections)
  - [4.5 Issues and Reports](#45-issues-and-reports)
- [5. Surface](#5-surface)
  - [5.1 Hi-fi](#51-hi-fi-prototype) 
  - [5.2 Hi-Fi Evolution and Heuristics](#52-hi-fi-evolution-and-heuristics)
- [6. AI Integration](#6-ai-integration)
  - [6.1. Radar](#61-radar)
  - [6.2. Human-AI Interaction](#62-human-ai-interaction)
  - [6.3. Design Revisions](#63-design-revisions)
- [7. AI Usage Log](#7-ai-usage-log)

## 1. Introduction

### 1.1. Problem
Rural Drinking Water (APR - Agua Potable Rural) committees are vital, community-driven organizations responsible for extracting, treating, and distributing water in remote areas unserved by large utility companies. The APR program has operated as a state-supported public policy for over 60 years, and there are currently more than 2,400 operational APR systems across Chile. These systems are much more than just infrastructure; they represent a fundamental pillar for health, equity, economic development, and social justice, providing essential water and sanitation access to over 2.2 million rural residents.

However, despite their massive scale and critical importance, the daily administration of these systems—including meter readings, billing, service cutoffs, assemblies, and tracking overdue payments—remains largely manual and paper-based, relying heavily on the efforts of volunteer local leaders.

Transitioning this outdated management system to a digital platform presents two distinct User Experience challenges:

* Disparate Digital Literacy: There is a technological gap between the committee board (administrators) and the cooperative members (consumers). Because many rural residents face digital illiteracy, any technological solution must drastically minimize friction and leverage familiar communication tools to ensure successful adoption.

* Social Data Sensitivity: In small, tight-knit localities, the design object is inherently collective. The way community information is handled and displayed has direct social consequences. The system must guarantee strict privacy so that sensitive data, such as a neighbor's overdue debts, is never exposed to the broader community.

### 1.2. Solution
H2Organize is a digital management platform designed specifically to address the administrative and social realities of Rural Drinking Water (APR) committees. Our goal is to streamline the committee's workload while providing an accessible, frictionless experience for all community members, regardless of their digital literacy levels.

The proposed solution operates on two main fronts, supported by a familiar communication channel:

* Administrative Web Dashboard (For the Board): A centralized web platform that allows the committee leaders to easily manage daily operations. This includes tools for recording monthly meter measurements, maintaining an updated member directory, tracking overall water consumption, and generating billing statements efficiently.

* Private Member Portal (For the Community): A secure, simplified access point where individual members can view their personal consumption data and access a payment gateway. This ensures transparency and autonomy while strictly protecting each user's financial privacy from the rest of the community.

* Frictionless Notifications (WhatsApp Integration): To bridge the digital divide, H2Organize will leverage WhatsApp as its primary notification system. Since WhatsApp is already the established and trusted tool for coordination in these rural communities, using it for automated alerts (such as new bills, payment reminders, or service updates) drastically reduces the learning curve and ensures critical information reaches everyone.

### 1.3. Team and Roles
* Francisco Lizama → Project Manager
* Gabriel Valenzuela → UX Researcher
* José Francisco Saldias → QA Specialist

## 2. Strategy and Scope

The strategy for H2Organize is centered on bridging the digital divide in rural communities while ensuring absolute data privacy. Our scope focuses on developing essential administrative and communication features that deliver immediate value without overwhelming users who have limited technological resources. To align our decisions with actual community needs, we researched the user base and mapped their requirements.

### 2.1. UX Personas

**Persona 1: Juan**

As the president and main provider for his family, Juan has lived in the rural Temuco community his entire life and carries the heavy burden of keeping the system operational. Despite his deep knowledge of the APR system, he has very little experience using digital platforms. His major pain points are manual recordkeeping and the resulting wasted time. He needs simple, affordable software that remains reliable during periods of poor connectivity to reduce the time spent recording and collecting water charges.

![UX Persona - Juan](docs/images/PersonaCanvas/1Juan.png)

**Persona 2: Pedro** 

Pedro represents the elderly segment of the community; he is retired, has limited digital skills, and relies on younger family members for assistance. His greatest frustrations stem from his limited technology skills, difficulty seeing clearly, and a general distrust of digital systems. Furthermore, he struggles to navigate menus with many options. For Pedro, the system must provide simple software with technical support, ensuring strict privacy for his bills and payments.

![UX Persona - Pedro](docs/images/PersonaCanvas/2Pedro.png)

**Persona 3: Juana**

Holding a master's degree in Mathematical Civil Engineering, Juana represents users with high digital literacy. Her pain points revolve around the uncertainty of her bills, the difficulty in reporting errors to the committee leadership, and having little time to follow up on her water usage records. She requires simple, intuitive software that provides payment estimates and a quick way to report errors in water charges to save time.

![UX Persona - Juana](docs/images/PersonaCanvas/3Juana.png)

**Persona 4: Julio**

Julio has worked as the system operator for four years and directly faces the challenges of fieldwork. His main pain points are manual recordkeeping and wasted time. He needs simple and intuitive software that is reliable in areas with poor connectivity to allow for the quick and easy submission of meter readings. His broader goals include improving communication with the committee, making health recordkeeping easier, and receiving notifications about water supply interruptions.

![UX Persona - Julio](docs/images/PersonaCanvas/4Julio.png)

### 2.2. Value Proposition Canvas

![Value Proposition Canvas](docs/images/ValuePropositionCanvas/VPC.png)

The "Value Proposition Canvas" ensured that the features of H2Organize directly address the frustrations of our personas while delivering tangible benefits.

**Customer Profile** 
- Customer Jobs: The users are trying to protect sensitive data, record water consumption and payments, and share important notices such as water outages or member meetings.
- Pains: Currently, users experience negative situations related to inefficient management and communication. They are heavily frustrated by the complexity of the current system, its lack of scalability, and a significant lack of privacy.
- Gains: Users expect and wish for time savings, the creation of historical records, and easier APR management. They also expect the system to produce fewer errors and provide better communication with users.

**Value Map** 
- Features: To address the customer jobs, the product includes a member portal, meter reading records, and an automated billing system.
- Pain Relievers: The software directly relieves user frustrations because it reduces manual administration and prevents data exposure.
- Generate Satisfaction: The product creates value and satisfaction by delivering significant time savings, ease of use, and clear information for members.

### 2.3. Customer Journey Map

The Customer Journey Map outlines the end-to-end experience of our primary users. Its purpose is to visualize their interactions with H2Organize across different stages, from initially discovering the platform to daily operation and long-term loyalty. By mapping out their specific goals, touchpoints, and pain points at each step, this tool ensures our design strategy directly addresses their needs.

![Customer Journey Map](docs/images/CustomerJourneyMap/CJM.png)

### 2.4. Benchmarking

UX benchmarking compares existing products to identify useful features and usability improvements. We analyzed **Sistema APR**, **ComunidadFeliz**, and **Banco Falabella** to guide H2Organize’s design.

Each platform provides a different perspective: rural water management, community administration, and clear financial interactions. Together, they help us understand how to simplify everyday tasks for our users.

![H2Organize Benchmark](docs/images/benchmark/H2Organize.png)

We summarized our findings in this image and included a detailed benchmark analysis [Benchmark.md](docs/Benchmark.md) to explain the observations behind our design decisions.

## 3. Structure

Building on the benchmark findings, H2Organize organizes navigation around each user's responsibilities and familiarity with technology. The committee needs a workspace to manage community information and payments, while operators need a practical interface for recording readings in the field.

For community members, even a simple menu may be a barrier. Their experience therefore begins with a personal WhatsApp link that provides access to payment and payment history without requiring a login.

### 3.1. Navigation Flow

The platform follows three main paths:

**Committee — Web interface:** After logging in, the committee accesses a dashboard with sections for members, readings, billing and payments, and incidents. Each section provides access to the information and actions needed to manage the community.
**Operator — Mobile and tablet interface:** After logging in, the operator finds a meter, enters its reading and any observations, saves the information, and continues to the next meter.
 **Member — Mobile payment:** A personal WhatsApp link opens "**Pagar mi cuenta**" directly. After a payment attempt, the member returns to **Resumen mensual**, which shows whether the payment succeeded and the remaining debt. From there, they can view their payment history or return to pay if a balance remains.

Each interface focuses on the tasks its users need to complete, keeping daily administration organized and the member's payment process easy to follow.

![H2Organize navigation flow for committee, operator, and member](docs/images/navigation/H2Organize-navigation-horizontal.png)

## 4. Layer Skeleton

**Interactive Figma Canvas:** [View Low-Fidelity Wireframes](https://www.figma.com/design/7bfLmHadeUUsBypPj2g5Yz/Wireframes?node-id=82-1493&t=Wbqk4IApEv1jXSIO-1)

These low-fidelity wireframes focus on layout distribution, information architecture, navigation flow, and functional hierarchy across the system modules.

### 4.1. Main Dashboard
**Function:** Centralize real-time global operational visibility for the APR committee.

![H2Organize Main Dashboard](docs/images/Wireframes/1_Dashboard.png)

**Functional Description:** 
- Displays strategic KPIs at the top (total monthly collection, total accumulated consumption in m³, percentage of members up to date, and number of active alerts).
- Features an interactive consumption chart broken down by sector (North, West, Highway, Downtown, South) to identify demand anomalies by area.
- Provides a quick-access panel for frequent operational tasks (registering new readings, generating bulk bills, and sending WhatsApp notices).
- Includes a condensed reference table for quick lookup of members' operational and payment status.

### 4.2. Member Directory
**Function:** Manage the master registry of affiliated members and their financial/operational status.

![H2Organize Main Dashboard](docs/images/Wireframes/2_SociosList.png)

**Functional Description:** 
- Consolidates community status metrics (total registered members, members up to date, and members with pending debt).
- Provides filtering tools by geographic sector and search capabilities by name, RUT, or meter number.
- Displays a detailed data table with individual member information (Meter No., sector, monthly recorded consumption, billed amount, and payment status).
- Features direct row-level action buttons ("Ver detalles") and the primary "+ Agregar socio" entry point.

### 4.3. Meter Readings
**Function:** Monitor and manage the monthly field reading collection process.

![H2Organize Main Dashboard](docs/images/Wireframes/3_WaterUsage.png)

**Functional Description:** 
- Displays metrics tracking reading collection progress (recorded readings, pending readings, and issued reports).
- Integrates an operational control table with separate status fields: Reading Status ("Registrada", "Anómala", "Pendiente") and Meter Condition ("Operativo", "Manipulado", "Averiado").
- Enables early detection of physical or visual anomalies in meters prior to the billing process.

### 4.4. Billing and Collections
**Function:** Manage revenue collection, billing document issuance, and overdue account tracking.

![H2Organize Main Dashboard](docs/images/Wireframes/4_Billing.png)

**Functional Description:** 
- Offers tabbed navigation (*Boletas y cobros*, *Atrasos*, *Multas*) to categorize different financial transaction types.
- Displays total monthly collections and the number of bills in pending, paid, or overdue status.
- Facilitates batch bill generation and individual balance breakdowns.
- Maintains a clear conceptual separation between regular water consumption bills and penalty charges applied via fines.

### 4.5. Issues and Reports
**Function:** Log, process, and track technical failures, equipment tampering, and operational irregularities.

![H2Organize Main Dashboard](docs/images/Wireframes/5_Issues.png)

**Functional Description:** 
- Displays event management indicators (total issues, pending review, tampered/damaged meters, and resolved/penalized cases).
- Includes a filtering system by event type (*Manipulado, Averiado, Consumo Anómalo, Inaccesible*) and case status (*Pendiente, En revisión, Resuelto*).
- Lists logged issues with their unique report ID (`INC-XXX`), registration date, sector, and action buttons ("Ver detalle") to enable resolution or sanction workflows.

# 5. Surface

### 5.1 Hi-Fi Prototype

Below is a selection of high-fidelity screens showcasing the core workflows of **H2Organize**, covering the administrative dashboard, the mobile meter-reading interface, and the member portal.

![H2Organize - Main Dashboard](<docs/images/hi-fi/D02_Panel_principal_(Inicio).png>)
![H2Organize - Member Directory](docs/images/hi-fi/D03_Directorio_de_socios_Lista.png)
![H2Organize - Operator Main Menu](<docs/images/hi-fi/M03_Menú_principal_(operador).png>)
![H2Organize - Mobile Meter Readings](docs/images/hi-fi/M04_Ingreso_de_lecturas_Móvil.png)
![H2Organize - Member Monthly Summary](docs/images/hi-fi/S01_Mi_Agua_Potable_Resumen_mensual.png)
![H2Organize - Member Bill Payment](docs/images/hi-fi/S02_Mi_Agua_Potable_Pagar_mi_cuenta.png)

The complete interactive prototype can be explored in our [Figma Hi-Fi Project](https://www.figma.com/design/tZlwdmhtDT9m3WLjeJsZVi/Hi-Fi?node-id=0-1&p=f&t=Jh0oPIuUe5lUIzW9-0), or download the full static screen exports in PDF format:

*   [Hi-Fi Prototype — Desktop Version (PDF)](docs/Hi-Fi_desktop.pdf)
*   [Hi-Fi Prototype — Mobile Version (PDF)](docs/Hi-Fi_movil.pdf)

> [!NOTE]
> GitHub cannot render PDF previews. Please download the files to view their contents.



### 5.2 Hi-Fi Evolution and Heuristics

Based on the heuristic evaluation conducted by the Loop team, we iterated on our high-fidelity prototypes to improve system status visibility, readability, accessibility, and multi-step workflow clarity across both desktop and mobile views.

* **Legacy Hi-Fi Prototype:** [View Legacy Figma / PDF](https://www.figma.com/design/nf3zl5ab6SgCAwkEDvPCjd/Hi-Fi-v1---Legacy?node-id=0-1&p=f&t=eMZtVmfMEGJJ1kAv-0)
* **Current Hi-Fi Prototype:** [View Current Figma / PDF](https://www.figma.com/design/tZlwdmhtDT9m3WLjeJsZVi/Hi-Fi?node-id=0-1&p=f&t=Jh0oPIuUe5lUIzW9-0)

#### Key Improvements & Visual Comparison

| Component | Problem | Legacy | Solution | Current |
|---|---|---|---|---|
| **D02 · Main Dashboard** | Solid pill-shaped payment status badges (`Al día`, `Vencido`, `Pendiente`) had low contrast (white text on green/salmon) and looked like clickable buttons. Also missing "Radar" and "Ayuda" in the sidebar. | ![Legacy Dashboard](docs/images/hi-fi-evolution/legacy/DashboardLegacy.png) | Redesigned status indicators into flat, light-tinted tags with colored borders, icons, and high-contrast text to improve readability and prevent confusion with interactive actions; added "Radar" and "Ayuda" to the sidebar; sorted the member table alphabetically. | ![Current Dashboard](docs/images/hi-fi-evolution/updated/Dashboard.png) |
| **M02 · Operator Registration** | Single-screen registration form lacked a clear progression, a consistent back button, and guidance on how alerts and recovery links are delivered. | ![Legacy Registration](docs/images/hi-fi-evolution/legacy/RegistroLegacy.png) | Replaced with a guided 3-step flow (`1. Código` → `2. Datos` → `3. Contraseña`) using a progress indicator, a top-left "Volver" button, and a WhatsApp phone field explaining notification delivery. | ![Current Registration](docs/images/hi-fi-evolution/updated/Registro.png) |
| **M03 · Operator Main Menu** | Member list lacked visible reading status indicators and quick filtering options, making field scanning slower. | ![Legacy Operator Menu](docs/images/hi-fi-evolution/legacy/OperatorMainMenuLegacy.png) | Added reading status badges (`Pendiente`, `Registrada`, `Anómala`) with icons next to each member, introduced a status filter dropdown (`Todos`), and refined header alignment. | ![Current Operator Menu](docs/images/hi-fi-evolution/updated/OperatorMainMenu.png) |
| **M03 · Status Filter Options** | Operators had no way to filter their assigned route list by reading status. | *Not available in legacy version* | Added a new dropdown component allowing operators to filter quickly by `Todos`, `Pendiente`, `Registrada`, or `Anómala`. | ![Status Filter Dropdown](docs/images/hi-fi-evolution/updated/Filter.png) |

> [!NOTE]
> The "Current version" reflects the state of the prototype as of December 23, 2026, and may continue to evolve with future iterations.


# 6. AI Integration

### 6.1. Radar

Radar is an AI-powered assistant integrated into the administrative dashboard of H2Organize. It analyzes APR records to generate financial and operational recommendations at the request of administrative users.

Its design addresses Juan's need to simplify administrative tasks, reduce the time spent reviewing records and support informed decision-making.

Radar supports the Service stage of the [Customer Journey Map](#23-customer-journey-map), where administrators manage monthly readings, billing and payments. By identifying patterns across APR records and producing contextual recommendations, it reduces the manual effort required to interpret financial and operational information.

**Functional Description:**

- **Financial Overview:** Monthly revenue analysis and projections.
- **Payment Analysis:** Identification of payment trends and outstanding balances.
- **Debt Collection Strategy:** Recommendations for recovering overdue payments.
- **Abnormal Meter Reading Detection:** Identification of unusual consumption patterns.
- **Operational Diagnosis:** Analysis of reported incidents and recurring infrastructure failures.

### 6.2. Human-AI Interaction

Radar was evaluated using the 18 Human-AI Interaction Guidelines proposed by Amershi et al. (2019).

The evaluation focused on transparency, reliability, error management and user control. Following the initial audit, the interfaces were revised and evaluated again.

| Judgment | Initial evaluation | Re-evaluation |
|---|:---:|:---:|
| Complies | 5 | 11 |
| Partially complies | 2 | 1 |
| Does not comply | 7 | 2 |
| Not applicable | 4 | 4 |

The complete evaluation, error and uncertainty matrix, autonomy contract, evaluation plan and supporting interface evidence are available in the [Radar HAI Self-Audit](docs/Radar-HAI-Self-Audit.md).

### 6.3. Design Revisions

Based on the audit results, the following improvements were introduced:

- Clarification of AI-generated results, their limitations and the criteria behind recommendations.
- Error reporting and analysis correction mechanisms.
- Feedback submission for individual recommendations.
- An alternative screen for situations where insufficient information prevents a reliable analysis.
- Consistent criteria for debt collection recommendations.

These revisions improve transparency and user control while preserving the administrative team's authority over financial and operational decisions.

For reference, both versions of the interfaces are available as screen exports from the Figma prototype:

- [Original Radar interfaces](docs/images/radar-hai-before/)
- [Revised Radar interfaces](docs/images/radar-hai-final/)

# 7. AI Usage Log

In accordance with Milestone 1 guidelines, all core UX research, problem framing, personas, value propositions, customer jouney map, benchmarking, navigation flows and wireframes were researched, designed and produced manually by the team.

For a complete breakdown of the tools, prompts and human decision trace, see the [AI Usage Log](docs/AI_Usage_Log.md)
