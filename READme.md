# Word2Vec on Amazon Cell Phones & Accessories Reviews

This project demonstrates how to train a **Word2Vec** model using the **Gensim** library on the Amazon Cell Phones & Accessories Reviews dataset.

## Features

- Text preprocessing using Gensim
- Vocabulary building
- Word2Vec model training
- Finding similar words using `most_similar()`

## Dataset

Download the dataset from:

http://snap.stanford.edu/data/amazon/productGraph/categoryFiles/reviews_Cell_Phones_and_Accessories_5.json.gz

After downloading, extract the file and place `Cell_Phones_and_Accessories_5.json` in the project directory.

> **Note:** The dataset is not included in this repository because it exceeds GitHub's file size limit.

## Requirements

- Python
- Pandas
- Gensim
- Jupyter Notebook

## Example

```python
model.wv.most_similar("good")
```

## Author

**Arish Ahmed**  
B.Tech, NIT Kurukshetra
