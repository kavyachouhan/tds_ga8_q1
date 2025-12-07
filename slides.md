# Quarterly Earnings — Q4 Report

**Prepared by:** 23f2005444@ds.study.iitm.ac.in

---

## Agenda
1. Highlights
2. Revenue & Profit
3. Key drivers
4. Technical annex

---

## Highlights
- Revenue growth: **+8.2% QoQ**. <span class="fragment">Strong retail performance.</span>
- Net margin: **5.6%**. <span class="fragment">Improved cost controls.</span>
- Guidance: <span class="fragment">Conservative for next quarter.</span>

Note: This slide uses fragments for progressive reveal.

---

## Example Markdown Slide (you can edit directly)
This slide is written in **Markdown**.  
- Use normal Markdown syntax.
- Use `---` (three dashes) to separate slides.

<aside class="notes">
This is a speaker note for the presenter. Remind them to mention the guidance comment.
</aside>

---

## Financial formula (math)
Display formula (presented with MathJax):

**Return on Equity (ROE):**

\[
\text{ROE} = \frac{\text{Net Income}}{\text{Shareholder's Equity}} = \frac{NI}{SE}
\]

**Earnings per Share (EPS) — diluted:**

$$
\text{EPS} = \frac{\text{Net Income} - \text{Preferred Dividends}}{\text{Weighted Average Shares Outstanding}}
$$

<aside class="notes">
Explain the drivers behind ROE changes this quarter.
</aside>

---

## Code sample (syntax highlighting)
Below is a sample Python snippet (highlighted when Reveal's highlight plugin runs):

```python
def forecast_revenue(current, growth_rate):
    """
    Simple revenue forecast for next quarter.
    """
    return current * (1 + growth_rate)

if __name__ == "__main__":
    current_rev = 12_500_000
    print(f"Next quarter forecast: {forecast_revenue(current_rev, 0.08):,.0f}")
