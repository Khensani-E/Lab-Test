# Lab-Test
Question 1 (10 Marks): Giving Computers the Ability to Learn from Data

1.1 Explain why supervised learning requires labeled examples of books. (3 Marks)
Supervised learning requires labeled examples (input paired with correct output/category) because the model learns by minimizing the error between its prediction and the true label. Without these labels, there is no target for the model to learn from, making learning impossible.

1.2 Describe why clustering is considered an unsupervised learning method. (3 Marks)
Clustering is unsupervised because it uses only unlabeled data. The algorithm discovers patterns and forms groups based on similarity without predefined categories.

1.3 In what way does reinforcement learning improve upon simple trial-and-error? (4 Marks)
Reward-Based Learning: RL assigns rewards or penalties to actions, allowing the agent to learn which behaviors lead to better outcomes over time.

Sequential Decision Making: Unlike basic trial-and-error, RL considers long-term consequences of actions. It learns optimal strategies (policies) by evaluating entire sequences of decisions.

Exploration vs. Exploitation: RL balances trying new actions (exploration) with using known successful ones (exploitation), which leads to more efficient learning than random guessing.

Policy Optimization: RL doesn't just memorize good actions—it generalizes across states and actions to develop a policy that works in varied situations.

Assigning rewards to sequences of actions (solves delayed reward problem).
Learning an optimal policy by balancing exploration and exploitation.

Question 2 (10 Marks): Training a Perceptron – Sorting Books
2.1 Interpret a prediction of -1 for book [3, 2]. (3 Marks)
A prediction of -1 means the Perceptron classified the book as Non-Fiction.

2.2 Total number of misclassifications across 10 epochs. (3 Marks)
Misclassifications per epoch:
[2, 1, 2, 1, 1, 1, 0, 0, 0, 0]
Total = 2 + 1 + 2 + 1 + 1 + 1 + 0 + 0 + 0 + 0 = 8

2.3 Why does error rate reach zero by the 7th epoch? (4 Marks)
Because at this point the dataset is linearly separable, and the Perceptron algorithm converges once it finds a perfect decision boundary.

Question 3 (10 Marks): Using scikit-learn Classifiers
3.1 Which classifier gave a clearer separation? (5 Marks)
Both Logistic Regression and Linear SVM showed clear separation, but SVM has better visuals as it maximizes the margin between classes.

3.2 Advantage of SVM with kernels over Logistic Regression. (5 Marks)
SVM with kernels can handle non-linear data using the kernel trick. Logistic Regression is only linear.

Question 4 (10 Marks): Building Good Training Sets – Data Preprocessing
4.1 Importance of feature scaling. (5 Marks)
Feature scaling:
Scaling helps prevent numerical instability by avoiding significant scale disparities between features, which can lead to numerical overflow or underflow problems.
Prevents large values from dominating.
Improves convergence speed.
Helps distance-based algorithms like SVM and KNN by ensuring that each feature contributes equally to the result. 

4.2 What if categorical variables remain unencoded? (5 Marks)
Model Incompatibility: Most machine learning algorithms (like linear regression, logistic regression, SVMs, and neural networks) require numerical input. Raw categorical values (e.g., "red", "blue", "green") can't be processed directly.

Training Errors: Algorithms may throw errors or silently misinterpret the data. For example, a model might treat string categories as ordinal or hash them arbitrarily, leading to unpredictable behavior.

Poor Model Performance:

Overfitting: If you use target encoding without proper care (e.g., using the full dataset to compute means), the model may memorize category-target relationships, inflating training metrics but failing on new data.

Underfitting: If categories are ignored or improperly handled, the model may miss important patterns, reducing predictive power.

Interpretability Issues: Without encoding, it's hard to understand how each category contributes to the prediction, especially in models that rely on coefficients (like linear regression).

Bias and Data Leakage: Improper encoding (like using target values during training) can leak information from the target into the features, leading to misleading results.

Question 5 (10 Marks): PCA – Compressing Data
5.1 Variance captured by first two principal components. (5 Marks)
97.77%

5.2 Why is PCA effective for visualization? (5 Marks)
It reduces dimensions while retaining important variance, enabling 2D or 3D visualizations of high-dimensional data.

Question 6 (10 Marks): Model Evaluation & Hyperparameter Tuning
6.1 Why cross-validation is reliable. (5 Marks)
Reduces Overfitting Risk: By training and testing on multiple splits of the data, cross-validation helps ensure the model isn’t just memorizing the training set.

Better Generalization: It simulates how the model will perform on new, unseen data by repeatedly validating on different subsets.

Efficient Use of Data: Especially valuable when data is limited, cross-validation maximizes the use of all available samples for both training and testing.

Performance Averaging: Instead of relying on a single train-test split, it averages performance across folds, giving a more stable and unbiased estimate.

Model Comparison: It allows fair comparison between models or hyperparameter settings by evaluating them under consistent conditions
6.2 How hyperparameter tuning prevents overfitting. (5 Marks)
Regularization Strength: Hyperparameters like L1 or L2 regularization penalize overly complex models by shrinking weights, which discourages memorization of training data.

Model Architecture Control: Tuning the number of layers or neurons in neural networks prevents the model from becoming too expressive and fitting noise in the data.

Learning Rate Adjustment: A well-tuned learning rate ensures the model converges smoothly without oscillating or locking into local minima that represent overfitted solutions.

Early Stopping: This technique monitors validation performance and halts training when improvement stalls, preventing the model from continuing to fit the training data too closely.

Dropout Rate: In neural networks, dropout randomly disables neurons during training, forcing the model to generalize better rather than relying on specific pathways.

Question 7 (10 Marks): Ensemble Learning
7.1 Why ensembles outperform single models. (5 Marks)
Reduce variance (Bagging)
Reduce bias (Boosting)
Improve robustness
7.2 Bagging vs Boosting performance. (5 Marks)
It depends on the dataset:
Bagging reduces variance.
Boosting reduces bias.

Question 8 (10 Marks): Sentiment Analysis
8.1 Sentiment of “The book was good”. (5 Marks)
Prediction: Positive (1)

8.2 Importance of text preprocessing. (5 Marks)
Improves Data Quality: Raw text often contains typos, slang, punctuation, and irrelevant symbols. Preprocessing removes noise and inconsistencies, making the data cleaner and more uniform.

Boosts Model Accuracy: Clean, normalized text helps models focus on meaningful patterns rather than distractions. This leads to better predictions and generalization.

Reduces Dimensionality: Techniques like stemming and lemmatization consolidate word variants (e.g., “running”, “ran”, “runs” → “run”), which reduces the vocabulary size and improves computational efficiency.

Enhances Feature Extraction: Preprocessing ensures that features like word frequency, sentiment, or topic relevance are extracted more accurately.

Enables Consistent Tokenization: Breaking text into tokens (words or phrases) becomes more reliable when the input is standardized.

Question 9 (10 Marks): Regression – Predicting Book Prices
9.1 Lower RMSE model. (5 Marks)
Random Forest Regressor: RMSE = 0.2237
Lower than Linear Regression = 0.7241

9.2 Why Random Forest outperforms Linear Regression. (5 Marks)
Handles non-linearity
Reduces overfitting
Captures feature interactions

Question 10 (10 Marks): Clustering

10.1 Do clusters match true labels? (5 Marks)
Yes, K-Means aligns closely with actual Iris species because the data is well-separated.

10.2 Why clustering is unsupervised. (5 Marks)
No labels are used — model discovers patterns based on similarity.

