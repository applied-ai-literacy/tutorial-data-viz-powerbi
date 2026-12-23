# Data Visualization with Power BI  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Visualizing data is one of the most powerful ways to communicate research findings, but visuals can also mislead if not designed ethically.  
This tutorial introduces **Power BI**, Microsoft’s data visualization and analytics platform, as a tool for creating accessible and transparent research dashboards. You’ll learn how to design charts and visuals that clearly represent uncertainty, ensure accessibility, and communicate complex findings responsibly.  
The focus is not just on how to make charts—but how to use visualization as a tool for clarity, inclusivity, and ethical storytelling.

## What You’ll Learn
- Import and prepare data in **Power BI** and **Excel Copilot**.  
- Create dashboards and visualizations that prioritize accessibility and context.  
- Represent uncertainty and data limitations transparently.  
- Apply ethical visualization principles to academic or community data.  
- Reflect on design decisions and responsible practice in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Power BI Desktop** – to design, format, and publish data dashboards.  
- **Excel Copilot** – to clean, summarize, and prepare data before visualization.  

## Prerequisites
- A work or school Microsoft account with access to **Power BI**. Personal accounts are not accepted.  
- **If you don’t see Copilot in Excel:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- A small, structured dataset (for example, survey responses or publication metrics).  
- Basic familiarity with tables, charts, and academic data interpretation.  

## Hands-On Build

### Step 1 – Prepare Data in Excel  
**What:** Open your dataset in **Excel Copilot** and ask:  
> “Summarize this data and identify variables suitable for visualization.”  
**Why:** Copilot can quickly identify relevant quantitative or categorical fields for visualization.  
**Validate:** The summary correctly lists variables such as “Age,” “Discipline,” or “Satisfaction Score.”

### Step 2 – Import Data into Power BI  
**What:** In Power BI Desktop, click **Get Data → Excel Workbook** and select your file.  
**Why:** Importing data ensures consistent formatting and a connected workflow between Excel and Power BI.  
**Validate:** The imported table appears under *Fields* with all columns correctly labeled.

### Step 3 – Create an Initial Visualization  
**What:** From the *Visualizations* pane, drag a field (e.g., “Satisfaction Score”) onto the canvas and select a chart type.  
**Why:** This provides a baseline visualization to verify that data loads correctly.  
**Validate:** The chart appears with labeled axes and correctly scaled values.

### Step 4 – Add Context and Labels  
**What:** Include descriptive titles, axis labels, and footnotes that explain units, sample size, or limitations.  
**Why:** Clear labeling prevents misinterpretation and supports academic transparency.  
**Validate:** Each chart includes readable text and contextual information.

### Step 5 – Apply Accessible Visual Design  
**What:** Use the **View → Accessibility** tools to test for color contrast and screen-reader compatibility.  
**Why:** Accessible design ensures all users, including those with disabilities, can interpret the data.  
**Validate:** Accessibility checker returns “No issues found” or lists remediated warnings.

### Step 6 – Represent Uncertainty  
**What:** Add error bars, confidence intervals, or descriptive annotations explaining missing data.  
**Why:** Ethical visualization communicates uncertainty instead of overstating results.  
**Validate:** The visualization includes clear visual or textual indicators of uncertainty.

### Step 7 – Create a Dashboard  
**What:** Combine multiple visuals (e.g., bar charts, line graphs, and maps) into a single Power BI report page.  
**Why:** Dashboards integrate multiple data perspectives into a cohesive narrative.  
**Validate:** All visuals align cleanly, share consistent color palettes, and update together when filtered.

### Step 8 – Publish or Export Responsibly  
**What:** Export the dashboard as a Power BI file (.pbix) or publish to the web if appropriate.  
**Why:** Public sharing requires careful review of confidentiality and licensing.  
**Validate:** Sensitive or identifiable data is removed before public posting.

### Step 9 – Reflect on Design Decisions  
**What:** Document why certain visualizations were chosen and how ethical design principles were applied.  
**Why:** Reflection reinforces responsible decision-making and future reproducibility.  
**Validate:** `/deliverables/REFLECTION.md` includes notes on accessibility, uncertainty, and design choices.

## Responsible AI Checklist
| Principle | Visualization Question |
|------------|------------------------|
| **Bias** | Does the visualization unintentionally privilege or exclude certain data? |
| **Consent** | Has permission been granted to visualize and share this dataset? |
| **Provenance** | Are data sources, transformations, and analysis steps clearly documented? |
| **Accessibility** | Can users with visual or cognitive impairments access the dashboard effectively? |
| **Contextual Risk** | Could simplified visuals distort meaning or misrepresent sensitive findings? |

## Validate & Troubleshoot
- **Missing data fields?** Check Excel data types and refresh the Power BI connection.  
- **Color contrast issues?** Switch to high-contrast palettes under *View → Themes*.  
- **File too large to publish?** Use *Data Reduction → Aggregate by Category* in Power BI.  
- **Accessibility checker errors?** Add text alternatives and ensure labels are not embedded in images.  

## Deliverable Checklist
- [ ] Imported and verified dataset.  
- [ ] Created accessible and contextualized visualizations.  
- [ ] Represented uncertainty clearly.  
- [ ] Reflected on ethical design in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
