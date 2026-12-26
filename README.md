# Which pizza sizes drive sales?

Large pizzas generated **45.27% of Supreme sales**. The Spicy Italian led sales value, while the Sicilian was ordered most often. Those two rankings inform different decisions about pricing and kitchen prep.

![Supreme pizza sales by size. Large sizes account for 45.27%, medium 31.93%, and small 22.80%.](Overview.svg)

[Download interactive dashboard](https://github.com/Fuqqu1711/Pizza-Sales-Report/raw/refs/heads/main/Dashboard.html) · [Power BI file](Pizza%20Sales%20Reporting.pbix)

Open the downloaded HTML file in a browser to explore the results by pizza size, switch between charts and tables, or export a CSV. The dashboard runs offline and contains only aggregate figures.

## Reading the Supreme category

| Size | Displayed sales | Category share |
|---|---:|---:|
| Large | $94,260 | 45.27% |
| Medium | $66,480 | 31.93% |
| Small | $47,460 | 22.80% |
| **Total** | **$208,200** | **100%** |

The size selector highlights each size within the Supreme category. The chart uses the rounded values in the [original report preview](dashboard_preview.png). That preview has **Supreme** selected and includes all sizes. The $208.2k figure is specific to that selection.

## What to check before planning stock

Large sizes lead sales value. Compare quantities sold and ingredient use before increasing prep volumes. Use the original Power BI file to explore other categories, sizes, hours and weekdays. The preview identifies the afternoon as the top period.

## Source

This is a portfolio exercise using sample sales data. The standalone view reproduces the visible category figures. The repository contains the Power BI model and preview, with no separate transaction export.

## Power BI design

The [report theme](ReportTheme.json) uses the palette and type sizes of the portfolio view. In Power BI Desktop, import it through **View → Themes → Browse for themes**. It sets styling defaults. The interactive HTML view is a separate layout, and the original Power BI file is preserved.

---

**Furqaan Panwala** · [Analytics portfolio](https://github.com/Fuqqu1711/Business-Anomaly-Revenue-Leakage-Dashboard/blob/main/PORTFOLIO.md) · [GitHub](https://github.com/Fuqqu1711)
