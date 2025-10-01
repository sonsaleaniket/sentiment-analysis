# Sentiment Analysis Project

A Python-based sentiment analysis tool using Hugging Face's Transformers library to analyze the emotional tone of text.

## Overview

This project demonstrates how to perform sentiment analysis on text using pre-trained models from Hugging Face. It can classify text as positive or negative and provides confidence scores for each prediction.

## Features

- **Pre-trained Model**: Uses DistilBERT model fine-tuned on SST-2 dataset
- **Batch Processing**: Analyze multiple texts at once
- **Interactive Mode**: Accept custom user input for sentiment analysis
- **Confidence Scores**: Provides confidence levels for each prediction
- **Long Text Support**: Handles both short sentences and longer paragraphs

## Requirements

The project requires the following Python packages:

- `torch` - PyTorch framework
- `torchvision` - Computer vision utilities
- `torchaudio` - Audio processing utilities
- `tokenizers` - Text tokenization
- `transformers` - Hugging Face transformers library

## Installation

1. Clone the repository:
```bash
git clone https://github.com/sonsaleaniket/sentiment-analysis.git
cd sentiment_analysis
```

2. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

Run the script to see sentiment analysis in action:

```bash
python sentiment_analysis.py
```

The script will:
1. Load the DistilBERT sentiment analysis model
2. Analyze predefined sample texts
3. Process a longer paragraph example
4. Prompt for custom user input

### Sample Output

```
Text: I love this product! It's amazing.
Sentiment: POSITIVE
Confidence: 0.99

Text: The service was terrible and I'm very disappointed.
Sentiment: NEGATIVE
Confidence: 0.99

Text: It's okay, not great but not bad either.
Sentiment: NEGATIVE
Confidence: 0.55
```

## Model Information

- **Model**: `distilbert-base-uncased-finetuned-sst-2-english`
- **Task**: Sentiment Analysis
- **Labels**: POSITIVE, NEGATIVE
- **Dataset**: Stanford Sentiment Treebank v2 (SST-2)

## Project Structure

```
sentiment_analysis/
├── sentiment_analysis.py    # Main script
├── requirements.txt         # Python dependencies
├── .gitignore              # Git ignore rules
└── README.md               # This file
```

## How It Works

1. **Model Loading**: The script initializes a sentiment analysis pipeline using Hugging Face's `transformers` library
2. **Text Processing**: Input texts are tokenized and processed by the DistilBERT model
3. **Prediction**: The model outputs sentiment labels (POSITIVE/NEGATIVE) with confidence scores
4. **Results Display**: Results are formatted and displayed with confidence percentages

## Customization

You can easily modify the script to:
- Use different sentiment analysis models
- Process text from files instead of hardcoded examples
- Add more sophisticated text preprocessing
- Implement batch processing for large datasets

## Dependencies

- **Python 3.7+**
- **PyTorch**: For the underlying neural network framework
- **Transformers**: For pre-trained models and pipelines
- **Tokenizers**: For efficient text tokenization

## License

This project is for educational purposes. Please check the licenses of the underlying models and libraries used.

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this project.

## Notes

- The model will be downloaded on first run (approximately 250MB)
- Internet connection is required for initial model download
- Subsequent runs will use the cached model
