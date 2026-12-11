# Applied AI Solutions for Business and Technology<br>

**Ravali Gangadi**<br>
Southwest Baptist University<br>
CIS 5523 - Applied AI Solutions for Business and Technology<br>

---

## Reflection<br>

**What I learned across all modules**<br>
In this course I completed seven projects that took me from the basics of machine learning to neural networks and natural language processing. I started with a review of machine learning concepts and an end-to-end project, then moved on to classification with MNIST, Support Vector Machines on the Wine dataset, Decision Trees, Dimensionality Reduction with PCA and t-SNE, Artificial Neural Networks with Keras, and an NLP project that classifies SMS messages as spam or ham.<br>
One of my biggest lessons came from the classification project. The model for digit 5 reached about 90% accuracy, but a dummy classifier could get almost the same score because the classes are imbalanced. For digit 3, the precision (0.9111), recall (0.6554), F1-score (0.7624), and ROC-AUC (0.9599) gave me a much clearer picture of how the model really performed.<br>
I also learned that overfitting is a real concern. Decision Trees can memorize training data, and neural networks can overfit when they are not designed or trained properly.<br>

**Skills I developed**<br>
- Data preprocessing: cleaning data, handling missing values, encoding, feature scaling, and building pipelines. For text, I cleaned messages by lowercasing, removing punctuation and stopwords, and converting them to numbers with Bag-of-Words.<br>
- Model training and evaluation: cross-validation, confusion matrix, precision, recall, F1-score, and ROC-AUC.<br>
- Model tuning: Grid Search and Randomized Search, tuning C and gamma for the SVM, and controlling tree size in Decision Trees.<br>
- Visualization: plotting results with Matplotlib, visualizing PCA and t-SNE projections, and comparing predicted and actual results.<br>
- Tools: Python, NumPy, Pandas, Matplotlib, Scikit-learn, and TensorFlow/Keras.<br>

**How these projects prepare me for real-world ML tasks**<br>
These projects gave me practice with the full workflow of a machine learning task: understanding the data, preparing it, choosing a model, training it, tuning it, and judging the results with suitable metrics. The topics connect to real uses such as fraud detection, loan approval, healthcare diagnosis support, and spam filtering. My NLP spam classifier reached about 98.4% test accuracy, and my neural network reached about 97.9% on the MNIST test data, so I now have hands-on experience building models that give useful results on real datasets.<br>

## AI Statement<br>

I used Generative AI tools, mainly Gemini, as a learning assistant during these projects. I used it to understand the assignment instructions, to understand the code and the concepts behind it, and to get help with parts of the Python code. When I ran into errors, I used it to debug them and find possible fixes. It also helped me understand the outputs and evaluation metrics when I was not sure what the results meant, and in the neural network project it helped me visualize the model so I could understand its structure better. I read the explanations, ran the code myself, checked the results, and made changes where they were needed. I wrote my own answers and reflections for each assignment, and I am responsible for the work I submitted.<br>

## Projects Completed in This Course<br>

**Project 1 Chapter 1: Machine Learning Review**<br>
I reviewed the fundamentals of machine learning and worked through an end-to-end machine learning project on housing data. This covered exploring and visualizing the data, preparing it with pipelines, training several models, comparing them with cross-validation, and fine-tuning the best one with Grid Search and Randomized Search.<br>

**Project 2 Chapter 3: Classification**<br>
I trained binary classifiers on the MNIST dataset for the digits 5 and 3 and measured them with cross-validation, the confusion matrix, precision, recall, F1-score, and the ROC curve.<br>

**Project 3 Chapter 5: Support Vector Machines**<br>
I trained SVM models on the Wine dataset, compared LinearSVC with kernelized SVM, and tuned C and gamma with randomized search.<br>

**Project 4 Chapter 6: Decision Trees**<br>
I trained Decision Tree classifiers, looked at how they split the data, and wrote about overfitting and real-world uses such as loan approval and patient classification.<br>

**Project 5 Chapter 8: Dimensionality Reduction**<br>
I used PCA and t-SNE to reduce features and visualize high-dimensional data, and compared classifier performance before and after reducing the dimensions.<br>

**Project 6 Chapter 10: Artificial Neural Networks**<br>
I built and trained neural networks with Keras, evaluated them on test data, and wrote about how a perceptron works and the advantages and disadvantages of ANNs.<br>

**Project 7 Chapter 16: Natural Language Processing**<br>
I built an SMS spam classifier using text preprocessing, tokenization, Bag-of-Words with CountVectorizer, and a TensorFlow/Keras neural network, and tested it with an interactive interface.<br>

## Link to the Project Notebooks<br>

[Link to Project on Google](https://drive.google.com/drive/folders/1_gGxR6z3YQdi1n5t4AVtrH4iMqQ658op?usp=sharing)<br>

---

## Conclusion<br>

Completing these seven projects was a valuable learning experience for me. Each assignment showed me a different machine learning technique, and doing the work myself helped me connect the theory from the chapters with real programming. I can now choose a suitable algorithm, prepare the data, train a model, and judge the results with metrics such as precision, recall, and F1-score along with accuracy.<br>
This course has increased my interest in Artificial Intelligence and how it can be used in business and technology. I look forward to using these skills in future projects and real-world work.<br>

**Thank you for visiting my AI for Business Learning Portfolio!**<br>
