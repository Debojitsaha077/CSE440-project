# CSE440 Lab Project — Automated Policy & Institutional Text Mapping to UN SDGs (Group 4)

**Course:** CSE440: Natural Language Processing II (Lab Section 01, Group 4)  
**Institution:** Department of Computer Science and Engineering, BRAC University  

## Team Members
1. **Debojit Saha** (`23301338`)
2. **Karna Ghose** (`24241282`)
3. **Mohammed Naqibur Rahman** (`23201165`)
4. **Dipanjan Roy Dipro** (`23301479`)

## Project Summary
Multi-class English text classification mapping 43,025 policy and institutional excerpts from the OSDG Community Dataset (`2024-04-01`) into 16 UN Sustainable Development Goals (SDGs 1–16). Ten architectures (Logistic Regression, Naive Bayes, Random Forest, SimpleRNN, GRU, LSTM, BiSimpleRNN, BiGRU, BiLSTM, and BERT-base) were benchmarked on a single locked stratified split (30,978 train / 3,442 val / 8,605 test), with fine-tuned `bert-base-uncased` achieving **0.8150 test accuracy** and **0.7890 test macro-F1**.

## Submission Contents
- `Group4_23301338_23201165_23301479_24241282.ipynb` — Complete Jupyter Notebook with all outputs embedded
- `Group4_23301338_23201165_23301479_24241282.pdf` — Official ACL-style research report
- `Group4_23301338_23201165_23301479_24241282.zip` — Combined notebook + report submission archive
