# Sentiment Analysis Dashboard

An interactive Streamlit dashboard for analyzing sentiment in text data using Hugging Face models.

## Features
- Text input (direct entry or file upload)
- Batch sentiment analysis (positive/negative/neutral)
- Confidence scoring for each prediction
- Keyword extraction highlighting sentiment drivers
- Explanations for sentiment assignments
- Visualization: sentiment distribution, keyword cloud, comparative analysis
- Export results as CSV, JSON, or PDF
- Error handling for invalid inputs and API failures

## Setup
1. Clone this repository or copy the files to your project directory.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. (Optional) For PDF export, install [wkhtmltopdf](https://wkhtmltopdf.org/downloads.html) and ensure it's in your PATH.
4. Run the app:
   ```bash
   streamlit run app.py
   ```

## Usage
- Enter text directly or upload a CSV/TXT file with a `text` column.
- For comparative analysis, include a `source` or `category` column in your CSV.
- Click "Analyze" to process the texts.
- View results, visualizations, and download options.

## Limitations
- The model is English-only and may misclassify ambiguous or sarcastic text.
- Confidence scores below **0.6** are considered low reliability.
- Keyword extraction is unsupervised and may not always reflect true sentiment drivers.
- PDF export requires `pdfkit` and `wkhtmltopdf` installed.

## Confidence Threshold
- Predictions with a confidence score below **0.6** are flagged as low confidence in the results table.

## License
MIT 