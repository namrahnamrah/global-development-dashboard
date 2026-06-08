# Global Development Indicators Dashboard

Interactive Tableau dashboard analysing the relationship between economic development, CO₂ emissions, renewable energy use, and life expectancy across 100+ countries. Built for a policy-analyst persona, with a second implementation in Power BI and K-Means clustering for multi-variable country profiling.

---

## Dashboard Views

| View | Chart Type | Question Answered |
|------|-----------|-------------------|
| GDP per capita vs CO₂ emissions | Scatter plot + trend line | Do richer countries emit more? |
| CO₂ emissions trend over time | Line chart | How have emissions changed by country? |
| Life expectancy vs CO₂ emissions | Geographic map | How do social and environmental outcomes vary globally? |
| Renewable energy vs CO₂ emissions | Scatter plot + clustering | Does renewable energy reduce emissions? |

---

## Key Findings

- **GDP and emissions are positively correlated** — the trend line slopes upward, but the wide spread of points shows GDP alone doesn't explain emissions. Energy mix, industrial activity, and policy all play a role.
- **Emissions trends differ sharply by country** — some high-emission countries show clear declines; others remain stable or fluctuate, reflecting national energy systems and policy decisions.
- **Renewable energy is negatively associated with emissions** — countries with higher renewable energy use tend to emit less CO₂ per capita, but it is not the only driver.
- **Country clustering reveals 4 distinct development-emission profiles** — grouping by GDP, CO₂, renewable energy %, and life expectancy shows countries do not follow a single development path.

---

## Dataset

- **Source:** World Bank World Development Indicators + Our World in Data (CO₂ and Energy datasets)
- **Coverage:** 100+ countries, 1999–2024
- **Key variables:** GDP per capita, CO₂ emissions per capita, renewable energy %, life expectancy, population, year
- Data combined into a single country-year table; per-capita indicators averaged (not summed) to ensure valid cross-country comparison

---

## Implementation

### Tableau (Primary)
- 2×2 dashboard layout — all views visible on one screen, no scrolling
- Country and year filters for interactive exploration
- Dashboard actions enable cross-view highlighting
- Tableau Story sheet walkthrough — one story point per analytical question
- Built-in clustering applied to the complex question view (4 clusters: GDP, CO₂, renewable energy %, life expectancy)

### Power BI (Second Implementation)
- Same analytical structure transferred to Power BI
- Map visual replaced with treemap due to platform map security settings
- Demonstrates how the same design adapts across different BI tools

---

## Clustering / Data Modelling

Applied Tableau's built-in clustering to group countries by development and emissions profile using 4 variables: GDP per capita, CO₂ emissions, renewable energy %, and life expectancy.

**Research question:** Can countries be grouped into similar development-emissions profiles based on these indicators?

**Result:** 4 clusters identified — ranging from high-GDP/high-emission profiles to lower-emission/more sustainable profiles — demonstrating that the renewable energy–emissions relationship cannot be understood from a single variable alone.

---

## Files

| File | Description |
|------|-------------|
| `developmentindicatortabaleau.twbx` | Tableau packaged workbook (dashboard + story) |
| `GlobaldevelopmentindicatorsDashboard.pbix` | Power BI dashboard |

---

## Tech Stack

`Tableau` · `Power BI` · `Python` · `K-Means Clustering` · `World Bank Data` · `Our World in Data`
