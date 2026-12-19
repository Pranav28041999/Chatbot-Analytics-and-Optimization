# Chatbot Analytics and Optimization

A KPI framework for measuring and improving a chatbot's performance: intent recognition quality, response speed, conversation flow, goal completion and the effect of an optimisation (A/B test). Built in Python as part of my MSc in Artificial Intelligence (BSBI Berlin), alongside my dissertation on chatbot usability.

> **Note on the data:** the intent dataset (`Intend_1.json`, 22 intents, 142 example utterances) is real. The predictions, response times, sessions, A/B conversions and satisfaction scores are **simulated**, so the pipeline can be demonstrated end to end. The numbers below show how the framework reports results, not the performance of a live bot.

## What the notebook measures

| Area | KPI | How it is shown |
| --- | --- | --- |
| Understanding | Intent recognition accuracy, per-intent precision / recall / F1 | Confusion matrix heatmap, classification report |
| Speed | Average response time, average first response time | Response-time histogram |
| Conversation flow | Which intent tends to follow which | Intent transition heatmap |
| Outcomes | Session completion rate | Funnel: session started → intent recognised → bot responded → goal completed |
| Optimisation | Conversion rate before vs. after a change | A/B test bar chart |
| Satisfaction | Average CSAT (1–5) | Summary metric |

All KPIs are collected into a single performance dashboard, and the processed data is exported to `chatbot_processed_metrics.csv`.

## Example output (simulated run)

| KPI | Value |
| --- | --- |
| Intent accuracy | 88.7% |
| Average response time | 878 ms |
| Average first response time | 1,417 ms |
| Completion rate | 85% |
| Conversion rate, baseline → optimised | 83.5% → 89.0% |
| Average CSAT | 3.9 / 5 |

## Run it

1. Open `Chatbot_Analytics_Optimization.ipynb` in Jupyter or Google Colab.
2. Upload `Intend_1.json` (included in this repo) and update `file_path` if needed.
3. Run all cells.

## Tech stack

Python · Pandas · NumPy · scikit-learn (metrics) · Matplotlib · Seaborn

## Next steps

- Replace the simulated predictions with a trained intent classifier (e.g. Rasa or a fine-tuned DistilBERT) and real conversation logs.
- Add the KPIs from my dissertation: **false refusal rate** and **repetitive reply rate**.
- Turn the dashboard into a Power BI or Streamlit report that refreshes automatically.

---

**Author:** Pranav Kumar Amarnath · MSc Artificial Intelligence, BSBI Berlin · [LinkedIn](https://www.linkedin.com/in/pranav-kumar2804)
