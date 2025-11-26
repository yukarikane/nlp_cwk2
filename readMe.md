Coursework 2: Multi-class Multi-label Movie Genre Classification

This README summarizes in detail what needs to be completed for the NLP Coursework 2 based on the official CW2 Description document.

⸻

📘 Overview

You must build a multi-class multi-label classifier that predicts one or more genres for a movie, given its title and plot synopsis.

There are 8 genre labels in fixed order:
	1.	comedy
	2.	cult
	3.	flashback
	4.	historical
	5.	revenge
	6.	romantic
	7.	scifi
	8.	violence

Each movie can have multiple labels, so this is multi-label classification.

You will implement three models:
	•	Task 1: Bi-directional LSTM (BiLSTM)
	•	Task 2: Fine-tuned RoBERTa-base
	•	Task 3: Model of your choice (≤ 600M parameters)

You will then generate predictions on a test dataset and submit 6 files (3 notebooks + 3 csv files) inside a single ZIP.

⸻

📦 Dataset Format

All datasets contain:

id, title, plot_synopsis, comedy, cult, flashback, historical, revenge, romantic, scifi, violence

	•	Training set: ~7000 samples
	•	Validation set: ~1000 samples
	•	Test set: same format but without labels

You must not merge training + validation for final training.

⸻

🧩 Tasks

⸻

✅ Task 1: Bi-directional LSTM (9 marks)

Build a text classifier using a BiLSTM on tokenized movie title + plot.

Required components
	•	Tokenization
	•	Word embeddings (random or pre-trained)
	•	Bi-directional LSTM
	•	Linear layer → 8 sigmoid outputs
	•	Loss: BCEWithLogitsLoss
	•	Validation for hyperparameters

Output

A CSV file without header:

movie_id, c0,c1,c2,c3,c4,c5,c6,c7

Following the exact genre order.

⸻

✅ Task 2: RoBERTa-base Fine-tuning (6 marks)

Use the pre-trained model:

https://huggingface.co/FacebookAI/roberta-base

Requirements
	•	Use HuggingFace Transformers
	•	Classification head: 768 → 8
	•	Loss: BCEWithLogitsLoss
	•	Use validation set to tune hyperparameters
	•	Allowed: free TPU/GPU on Colab/Kaggle

Output

CSV file formatted exactly like Task 1.

⸻

✅ Task 3: Custom Model ≤ 600M Params (3 marks)

You design a model aiming to beat Tasks 1 & 2.

You may choose:
	•	RoBERTa-large (355M)
	•	BERT-large (340M)
	•	DistilBERT + custom head
	•	BiGRU + Attention
	•	Longformer-base
	•	RoBERTa-base + improved training strategies

You may NOT:
	•	Exceed 600M parameters
	•	Use GPT-style generative models
	•	Submit something nearly identical to Task 2

Suggestions for improvement
	•	Longer max_seq_len
	•	Better learning rate schedule
	•	Weighted loss / Focal Loss for class imbalance
	•	Ensemble layer or attention pooling

Output

CSV file in the same required format.

⸻

📦 Final Submission Requirements

You must submit a zip file named:

studentID.zip

Inside it, include 6 files:

Task 1
	•	studentID_task1_code.ipynb
	•	studentID_task1_results.csv

Task 2
	•	studentID_task2_code.ipynb
	•	studentID_task2_results.csv

Task 3
	•	studentID_task3_code.ipynb
	•	studentID_task3_results.csv

⚠️ If naming is wrong → grading script fails → possible score = 0.

⸻

📝 Canvas Questionnaire (Mandatory)

Released 24 hours before the deadline.

Questions include:
	•	What models you implemented
	•	Preprocessing methods
	•	Hyperparameters you tuned
	•	Handling of class imbalance
	•	Design choices for each task

Your answers must match what is in your code.

⸻

🧪 Marking Breakdown

60% – Test Set Performance

Your test predictions are compared against gold labels.

40% – Code Quality + Questionnaire

Includes:
	•	Modular, clean notebook code
	•	Efficient implementation
	•	Good documentation
	•	No unnecessary computation
	•	Questionnaire completeness

To score above 70% (First Class):
	•	All tasks cleanly implemented
	•	At least one task ranked high among class submissions
	•	Good handling of rare labels
	•	Robust code, well-commented

⸻

⚠️ Forbidden Actions
	•	Using ChatGPT or other LLMs to generate test predictions (immediate academic malpractice)
	•	Collaborating with other students
	•	Changing genre order
	•	Including CSV headers
	•	Using paid GPU resources
	•	Using incorrect file names

⸻

📘 Optional Support

If needed, you can request help for:
	•	Writing the three full model implementations
	•	Choosing the best Task 3 model
	•	Designing hyperparameter searches
	•	Implementing class imbalance strategies
	•	Writing correct CSV export code
	•	Drafting questionnaire answers

Just specify what part you’d like to build next.