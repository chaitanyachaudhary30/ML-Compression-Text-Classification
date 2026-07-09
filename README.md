\# ML Compression for Sparse Text Classification



This project benchmarks data and feature compression techniques for sparse text classification on the 20 Newsgroups dataset.



\## Overview



The project studies how different compression strategies affect classification accuracy, macro-F1 score, and training time for sparse high-dimensional text data.



\## Methods



\- Random subsampling

\- Sensitivity-based coreset sampling

\- TF-IDF truncation

\- Sparse random projection

\- Signed feature hashing

\- Linear SVM and Logistic Regression

\- HashedNet-style compressed neural layer in PyTorch



\## Metrics



\- Accuracy

\- Macro-F1 score

\- CPU training time



\## Tech Stack



Python, Scikit-learn, PyTorch, NumPy, Pandas, Matplotlib, Jupyter Notebook



\## Main Notebook



See `ML\_Compression\_Text\_Classification.ipynb`.

