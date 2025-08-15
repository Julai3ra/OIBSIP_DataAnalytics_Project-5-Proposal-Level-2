# Autocomplete and Autocorrect NLP Project

## **Dataset**
- **Name:** Web Text Corpus
- **Source:** [Kaggle](https://www.kaggle.com/datasets/nltkdata/web-text-corpus)
- **License:** Other
- **Description:** A collection of diverse, contemporary text genres collected from publicly available web posts. The dataset contains both CSV and text files, with `webtext.csv` used for this project as it contains structured text data suitable for NLP tasks.


## **Objective**
The goal of this project is to explore and implement **autocomplete and autocorrect algorithms** using NLP techniques. The system aims to enhance text prediction and user experience by:
- Predicting the next word in a sentence (autocomplete).
- Correcting spelling errors in user input (autocorrect).


## **Steps Performed**
1. **Dataset Setup in Google Colab**
   - Downloaded the dataset from Kaggle and unzipped it.
   - Loaded `webtext.csv` into Colab.

2. **Text Preprocessing**
   - Lowercased text, removed newlines and non-alphabetic characters.
   - Tokenized sentences into words.

3. **Vocabulary & N-grams**
   - Built a vocabulary of unique words.
   - Created bi-grams and tri-grams for autocomplete predictions.

4. **Algorithm Implementation**
   - **Autocomplete:** Predicted next words using n-gram frequency.
   - **Autocorrect:** Corrected spelling using Levenshtein distance.
   - Combined both for interactive predictions.

5. **Interactive Testing**
   - Users can type any prefix to get autocorrected input and top word suggestions.

6. **Evaluation**
   - Tested on a sample of sentences.
   - Autocomplete accuracy calculated (≈0.19).

7. **Saving Models**
   - Saved n-gram dictionaries and vocabulary for reuse.


## **Insights & Recommendations**
- **Insights:**
  - N-gram models work reasonably for short context predictions.
  - Accuracy is limited (≈19%) due to diverse vocabulary and short context.
  - Autocorrect helps improve input quality before predictions.

- **Recommendations:**
  - Use higher-order n-grams or neural networks (LSTM/Transformers) for better accuracy.
  - Apply smoothing techniques to handle unseen n-grams.
  - Filter rare words to reduce noise and improve prediction relevance.


## **Tools Used**
- **Programming Language:** Python
- **Libraries:** NLTK, pandas, numpy, python-Levenshtein, pickle
- **Platform:** Google Colab


## **Outcome**
- Successfully implemented a combined **autocomplete + autocorrect system**.
- Built an **interactive interface** for live predictions in Colab.
- System demonstrates core NLP techniques, preprocessing, n-gram modeling, and basic evaluation.
