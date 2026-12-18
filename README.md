# MIT Data Visualization and Society

Assignment reports for MIT's Data Visualization and Society class. Each assignment is a standalone HTML report with its charts and sketches saved as images in the repo root.

## Assignments

- **Assignment 2 (`A2_report.html`)**: Exploratory analysis of Metro Boston residential sales transactions (2000-2023) under the subtheme "Speculation", covering data quality, investor activity, high-rise pricing, flip profits, and mortgage transactions over time.
- **Assignment 3 (`A3_report.html`)**: Reading and critique of a COVID-19 cases visualization, followed by hand-drawn sketches, a final heatmap design, and notes on design decisions.
- **Assignment 4 (`A4_report.html`)**: Two opposing visualizations for the proposition "Countries with higher renewable energy consumption have lower CO2 emissions per capita", one for and one against, with a final reflection.

## Viewing the Reports

The reports load images by relative path, so keep them in the same folder. Open an HTML file directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then open http://localhost:8000/A2_report.html
```

## Project Structure

```
A2_report.html, A3_report.html, A4_report.html   Assignment reports
*.png                                            Charts used in the reports
sketch 1-3.jpeg                                  Design sketches for Assignment 3
```
