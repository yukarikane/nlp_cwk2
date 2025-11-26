● This document contains details on coursework tasks, data, submission procedures and
marking. Please read carefully.
● You can re-use existing code or libraries that are publicly available, e.g., those from NLTK,
Gensim, scikit-learn, Hugging Face, PyTorch, or TensorFlow. Your implementation should be
in Python and run in Google Colab. Please only use free TPUs provided with either Colab or
Kaggle.
● This coursework is an individual assignment, for which you are NOT permitted to collaborate
with other students, and must NOT use any generative agents (such as ChatGPT) to produce
predictions on the test data. Any of these will be considered as academic malpractice.
● GTA support is available in drop-in session, advising on how to use a particular framework or
machine learning library. GTAs will NOT be able to help with the solution design or the design
choices you are making, or to check the “correctness” of your solutions.
● Any changes or clarification in this document will be announced via Canvas. Please make sure
you keep track on it.

Tasks
Your task is to implement, train and test a multi-class multi-label classifier to figure out genre(s) of a
given movie. There are 8 candidate genre classes, in the order of comedy, cult, flashback, historical,
revenge, romantic, scifi and violence. Each movie belongs to at least one class. The classifier should
be developed using the provided corpus of movie titles, plots and genres. You will build three classifiers
for movie genre prediction, by
• Task 1: Developing a bi-directional LSTM (9 marks).
• Task 2: Fine-tuning the pre-trained language model from the link below (6 marks).
Model link: https://huggingface.co/FacebookAI/roberta-base
• Task 3: Developing a model of your free choice, aiming to outperform the two models developed
for Tasks 1 and 2. This can be your own choice of language models (either pre-trained or not),
your own choices of hyperparameters, or your own model design, etc., under the constraint of
having less than 600 Million trainable model parameters (3 marks).
Note: The goal of task 3 is to encourage problem solving and innovative thinking/implementation,
not to improve performance by just using a larger model.
Datasets and Files
The dataset released to you for developing your classifier is a relatively large corpus of movie plot
synopses1, where a plot synopsis is a narrative summary of the movie plot. Each movie document has
its unique ID, is characterised by a title (title) and the narrative (plot_synopsis), and is assigned to one
or more genre tags (class labels). The dataset is split into a fixed training-validation partition. Three code
templates (one for each task) are provided to support your implementation and validation.
• The training data file consists of over 7,000 movie documents merged in a single CSV file. The first
three columns correspond to the unique ID, title and plot_synopsis of a movie. The remaining
columns correspond to the 8 classes, where “1” means that the movie belongs to this class, whereas
“0” not. The training data file contains header to inform you what each column is about.
• The validation data file consists of over 1,000 movie documents in the same format as the training
data file. It is provided ONLY to validate model settings (e.g., hyperparameter selection) for your
classifiers. To save the computing time, please do NOT train the final classifier on the merged
training and validation dataset.
• The code templates help structure your code, each containing the scoring script to evaluate your
classifier on the validation dataset. Further instructions are self-contained in the templates. Please
do NOT include any header when using the templates.
Finally, to test your developed classifier, a testing dataset will be released 24 hours before the submission
deadline.
• The test data file contains a set of movie documents in the same format as the training data, but
without the class labels. You should predict the class labels using each of the three classifiers
developed in tasks 1- 3, and submit the predicted results.
Model Development Hints
The classes in the corpus have an imbalanced distribution, i.e., some classes contain a lot more movie
instances than some other classes. You should take this into account. The training-validation
development strategy can be used to decide choices of model settings, e.g., hyperparameters. We
expect you to adopt the model choice that performs the best on the validation data.

Coursework Submission
1) A zip file with results
For each task, you should submit the following two files:
1. 2. A source code file as a Jupyter or Google Colab notebook.
Note: The file must be named strictly following this pattern: studentID
_
taskID_code.ipynb (e.g.
11112344_task2_code.ipynb). Do not use your user name in the file name; please use your
student ID (digits only). Make sure that your code uses the relative path to a folder with the
datasets, i.e., ./data/.
A result csv file for the test data.
Note: The result file must contain movie IDs and their predicted class labels, prepared in the
following format.

• The first column should be a unique movie ID. Please use the movie IDs as provided in the
test dataset, do NOT use their position (row index) in the file or a random number.
• The 8 columns of prediction result must be a binary label vector of length 8, where “1” means
the movie belongs to this class, while 0 not. The class order must strictly follow comedy,
cult, flashback, historical, revenge, romantic, scifi and violence. Any change in the order
will obviously affect your results, thus your marks.
• Please do NOT include any header in the submitted file.
• The result file should be named strictly following this pattern: studentID
_
For example, 11112344_task2_results.csv
taskID_results.csv.
You should submit a single zip file (named studentID.zip, e.g. 11112344.zip), which includes six files
(two files for each task), and upload it to Canvas using your own student ID. An example zip file will be
provided to assist your submission preparation, together with test data.
Please be aware of that your submission will be processed automatically. Any failure to adhere to the
file name conventions will likely result in 0 marks.
2) A Questionnaire
You will need to fill out a Canvas questionnaire describing your implementation, released 24 hours before
the coursework deadline. It will take less than 30 minutes, so please plan accordingly.

Your questionnaire answers will help us understand your submission. Here are some question examples.
What models you have implemented or fine-tuned, what pre-processing you have applied (if any); what
model parameters you have tuned, etc.
Submission Deadline
You should start submitting your work well before the deadline (14:00, 28th November 2025), as you
will need to fill in the questionnaire and upload the files.
This deadline is a hard one. Extensions can only be granted by the Department as a result of DASS or
formally processed Mitigating Circumstances (rather than by the lecturers or GTAs). Marks for late
submissions will be reduced in line with the university’s policy, again by the Department and not by the
lecturers.