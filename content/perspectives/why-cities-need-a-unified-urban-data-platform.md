---
title: "Why Cities Need a Unified Urban Data Platform: Lessons from Seoul, Da Nang and Bangladesh’s New Data Law"
date: '2026-12-13'
read_time: 12
excerpt: "A citywide data platform is not one giant database or a control-room screen. It is a governed way to connect authoritative spatial records, operational systems and public services while preserving institutional ownership, privacy and accountability."
topic: khulna-urban-governance
tags:
  - urban-governance
  - digital-government
  - geospatial
  - data-governance
  - smart-city
draft: false
featured: false
language: en
eyebrow: "Khulna Urban Transformation · Research Perspective 02"
---

A city does not become intelligent when it collects more data. It becomes more capable when the right person can find reliable information, understand where it came from, use it for a lawful purpose, and act before a preventable problem becomes a crisis.

That distinction matters for Khulna. The city’s drainage, roads, land-use decisions, public buildings, waste routes, water services and development projects are managed through different institutions and records. A map may show a drain, a project document may describe its construction, and a maintenance team may hold the latest inspection in a paper register. If those records cannot be reconciled, the city has information but not a dependable operating picture.

The proposal is not to build one enormous database that absorbs every agency’s records. It is to create a governed urban data platform: a set of interoperable services, shared spatial references, clear data responsibilities and practical decision workflows.

## The international lesson: connect systems around real work

Vietnam offers a particularly relevant recent example. Through the Disruptive Technologies for Public Asset Governance project, supported by Switzerland’s SECO and the World Bank, Ho Chi Minh City, Da Nang and Hue developed digital tools around specific administrative problems rather than starting with a generic smart-city dashboard.

Ho Chi Minh City introduced a flood exposure reporting and decision-support platform. Field staff record water levels and locations on mobile devices, which feed a shared dashboard. The World Bank reports that compilation time for flood reports fell from two hours to 90 minutes. Da Nang developed a geospatial public-buildings management system covering more than 5,000 buildings; a monitoring cycle that previously took 34 hours was reduced to 11. Hue developed a GIS-based planning platform that integrates zoning maps, parcel data and workflows. These are reported project results, not a guarantee that the same outcomes would occur in Khulna. Their common design lesson is more important: each system was built around an operational decision and a responsible team. ([World Bank, 24 June 2026](https://www.worldbank.org/en/news/feature/2026/06/24/building-smarter-cities-how-digital-tools-are-transforming-public-services-in-viet-nam))

Seoul’s Virtual Seoul, or S-Map, demonstrates a different layer. The city describes a 3D digital twin covering its 605.23 square kilometres, combining geospatial information with administrative, environmental and sensing data for analysis and simulation. The value is not the 3D appearance. It is the ability to examine how multiple urban conditions relate to one another before making a planning decision. ([Seoul Metropolitan Government, Spatial Data](https://english.seoul.go.kr/policy/smart-city/spatial-data/))

These examples point to a useful sequence: first make the records reliable; then connect the systems; then introduce advanced analytics and simulation where they improve a decision.

## Bangladesh now has a national interoperability framework

Khulna’s proposal must be designed around the current law, not an outdated policy assumption. The National Data Management Act, 2026 (Act No. 80 of 2026), enacted on 10 April 2026 and deemed effective from 6 November 2025, provides a national framework for data governance and interoperability. It defines interoperability across technological, semantic, legal and organisational dimensions. It also establishes the concepts of the Bangladesh National Data Governance and Interoperability Architecture (BNDIA) and the National Responsible Data Exchange (NRDEX). ([Official law, BDLaws](https://bdlaws.minlaw.gov.bd/act-print-1709.html); [ICT Division law listing](https://ictd.gov.bd/pages/laws))

Sections 29–30 organise data repositories into categories and require a phased approach, beginning with system interoperability and moving towards national data management and data-driven administration. Section 33 places responsibility on the head of each ministry, department and public, autonomous or statutory institution to prepare an interoperability roadmap, assign technical responsibility, approve data-exchange rules, maintain secure architecture and retain transaction records for audit. The law also contemplates standards and controlled exchange through NRDEX. ([National Data Management Act, 2026, sections 29–30](https://bdlaws.minlaw.gov.bd/act-1709/act-chapter-print-2762.html); [section 33](https://bdlaws.minlaw.gov.bd/act-1709/act-chapter-print-2763.html))

This is a significant foundation, but a national legal framework should not be confused with proof that every required platform, regulation, integration or institutional capability is already operational. KCC and KDA should verify the current implementation guidance, standards, responsible authority and applicable data-sharing arrangements before connecting systems. A local urban platform should be designed to comply with the national architecture as it is formally implemented, not invent a competing identity or data-exchange system.

## What should Khulna’s platform contain?

A practical platform can be organised into five layers.

**1. Authoritative spatial foundation.** Maintain a common coordinate reference and stable identifiers for roads, drains, culverts, canals, water bodies, public buildings, parks, waste facilities, planning zones and project areas. Each record should state who owns or maintains the asset, who supplied the data, when it was last verified and how accurate it is. A planning boundary, a construction drawing and a field-verified asset are different kinds of evidence; the platform must not blur them.

**2. Agency-owned operational systems.** KCC should retain its municipal service and asset systems. KDA should retain its statutory planning and development-control records. KWASA and other service providers should retain their own authoritative service records. The platform should connect these systems through approved interfaces and data-exchange agreements rather than copying every record into an uncontrolled central store.

**3. Workflow and decision services.** A reported blocked drain should connect to its location, catchment, asset custodian, inspection record, work order and verified closure. A planning application should connect to the applicable zoning and land-use layers. A flood observation should connect to the relevant drainage assets and response team. The platform is useful when it changes what an official can do, not merely what a screen can display.

**4. Analytics and public information.** Internal staff may need operational maps, trend analysis and exception alerts. Residents need a simpler view: service standards, complaint references, progress updates and aggregated performance. Public data should be designed for transparency without exposing personal details, sensitive infrastructure information or unverified allegations.

**5. Security, governance and audit.** Every dataset needs an accountable steward, classification, lawful purpose, access rules, retention period, update schedule and quality checks. Data access should be logged. Sensitive information should be minimised or pseudonymised where appropriate. Interfaces should use authenticated, authorised and auditable exchange mechanisms consistent with the national framework.

## A Khulna reference architecture

The following is a proposed local architecture, not a claim that these integrations already exist.

- **Source systems:** KCC service and asset registers; KDA planning and permit records; utility and agency datasets; project-management systems; field inspection records.
- **Interoperability layer:** documented APIs, agreed data schemas, stable identifiers, metadata catalogue and controlled exchange agreements, aligned with BNDIA and NRDEX requirements.
- **Urban data services:** geospatial asset registry, planning layers, case-management workflow, project register and data-quality monitoring.
- **Decision layer:** flood and drainage analysis, maintenance prioritisation, land-use change alerts, service-performance analysis and investment planning.
- **Public interface:** accessible complaint channels, service-status pages, open datasets where lawful, and ward-level performance summaries.

No single screen should become the platform’s source of truth. The authoritative record remains with the legally responsible institution. The shared platform should show provenance and the time of the last update.

## Start with two operational pilots

A citywide data programme is too broad to procure as one undefined technology package. Khulna should begin with two pilots that have measurable operational value.

The first should be a drainage and flood-response pilot in one selected catchment. It would combine verified drain and outlet assets, field observations, water-level records where available, maintenance history and a clear escalation workflow. The pilot should measure the time needed to record an incident, assign a response, inspect the location and verify that the problem has been addressed.

The second should be a public-asset and project-management pilot covering a defined set of KCC or KDA assets. It should connect location, custodian, condition, project status, maintenance responsibility and inspection history. The aim is to identify incomplete records, overdue maintenance and duplicated data collection—not to launch a 3D digital twin before the underlying inventory is reliable.

During the first 90 days, the institutions should agree on pilot boundaries, data owners, data-sharing rules, security controls, baseline measurements and a minimum common data model. Over the following six months, they can deploy the first workflows and assess data quality. Expansion should depend on independently reviewed results, staff adoption and a funded maintenance plan.

## What must not be built

Khulna should avoid five common mistakes: purchasing a proprietary platform before defining the business process; building a duplicate database that cannot be reconciled with agency records; treating satellite imagery as a legal land record; exposing personal or sensitive data through public dashboards; and funding sensors without funding the people who respond to their alerts.

Vendor contracts should require data portability, documented APIs, exportable records, security testing, system documentation, clear intellectual-property terms and a defined exit plan. The city should be able to change suppliers without losing its operational history.

## The measure of success

The success of a unified urban data platform is not the number of datasets, sensors or dashboard tiles. It is whether agencies can answer practical questions faster and more accurately: Which institution maintains this asset? What evidence supports this planning decision? Which service request is overdue? Where is maintenance repeatedly failing? Which investment will reduce the greatest verified risk?

For Khulna, the most valuable platform may initially be modest: a trusted asset register, a handful of reliable interfaces, a case workflow and an audit trail. That foundation can grow into advanced modelling later.

A city becomes data-driven not when every institution sees the same screen, but when each institution can make better decisions using evidence that other institutions can trust.

---

## Sources and research notes

1. Government of Bangladesh. *National Data Management Act, 2026* (Act No. 80 of 2026), especially sections 1, 2, 23, 29–30 and 33. [Official text](https://bdlaws.minlaw.gov.bd/act-print-1709.html).
2. Information and Communication Technology Division. *National Data Management Act, 2026*. [Official law listing](https://ictd.gov.bd/pages/laws).
3. World Bank. “Building Smarter Cities: How Digital Tools Are Transforming Public Services in Viet Nam.” 24 June 2026. [World Bank feature](https://www.worldbank.org/en/news/feature/2026/06/24/building-smarter-cities-how-digital-tools-are-transforming-public-services-in-viet-nam).
4. Seoul Metropolitan Government. “Spatial Data: Virtual Seoul (Digital Twin).” [Official city page](https://english.seoul.go.kr/policy/smart-city/spatial-data/).
5. OECD. *Governing the City*. OECD Publishing, 2015. [https://doi.org/10.1787/9789264226500-en](https://doi.org/10.1787/9789264226500-en).

**Evidence boundary:** The Vietnam figures are reported by the World Bank for specific project systems and should not be presented as guaranteed Khulna outcomes. Seoul’s S-Map description is the city government’s account of its own platform. The National Data Management Act establishes a legal framework; it does not by itself prove that all national standards or integrations are fully operational. The architecture and pilots proposed here are recommendations for feasibility assessment, not approved government projects.
