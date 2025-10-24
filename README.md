# Text Classification Research

## Abstract
This research presents a novel approach for Sexism Identification in textual content on Social Networks. We present an approach that involves meticulous pre-processing including removing de-duplication, text standardization, thorough data cleaning and data augmentation with the AEDA approach. We train two encoder-only Transformer models on the data and evaluate performance using the five-fold stratified cross validation technique. Our system scored good results in
the hard label prediction, on par with the top performing submissions of EXIST 2024.

## Objective
This research aims to implement effective data pre-processing and augmentation to boost model performance, and to execute a classification approach that will first classify whether a tweet contains sexism-related content, aiming for high accuracy in the binary task while ensuring model consistency and reliability through five-fold stratified cross-validation. We also compare and evaluate the effectiveness of transformer models in detecting nuanced expressions like implicit and sarcastic sexism, ultimately developing a unified approach capable of identifying and interpreting sexist content in both Spanish and English to ensure consistency and fairness across languages. There has been exciting advancements in Generative AI in the past few years and LLMs such as DeepSeek and Llama are being used in natural language understanding research. Through this research, we also aim to explore using GenAI LLMs for the sexism identification task along with our transformer model based approach.

## Dataset
The [EXIST 2024 Task 1 dataset](https://nlp.uned.es/exist2024/#data) follows the bilingual structure established in earlier editions, which includes tweets in both English and Spanish. The dataset includes a labeled training and a development set with binary labels provided by six annotators per tweet An unlabeled test set is also provided and is reserved for final evaluation by the event organizers. Since the official test set was provided unlabeled, our experiments relied exclusively on the training and validation sets for model development and evaluation. In our research approach, we converted the six annotator labels into a single hard label that reflects the consensus of annotation for the tweet for a hard label experiment. We also trained and evaluated our system for soft labels.

## Approach
- Preprocessing:
    - Removal of URL, user mentions (tags), time, dates and emojis
    - Coverting of compund hastags to constituent words
    - Expanding of contractions
    - Stripping special characters
    - Labels converted to binary representation
    - Majority Voting for hard label training
    - Probability Label for soft label training
- Data Augmentation:
    - [AEDA](https://aclanthology.org/2021.findings-emnlp.234/) involves segmenting sentences and inserting punctuation marks from a predefined set of characters [’.’, ’,’, ’!’, ’?’, ’;’, ‘:’, ‘(’, ‘)’]. AEDA is simple, computationally cheap technique that is very effective in generating diverse textual variations without significantly affecting the semantic meaning of the tweets, unlike other traditional text augmentation techniques such as random swap, synonym replacement, etc. It is specifically designed for short texts such as tweets, user reviews, etc. that tend to be informal and messy. The core idea behind this technique is to force robustness to noise. It is generally observed on social media networks such as twitter, that tweets contain random punctuation, inconsistent spacing and using punctuation for emotional emphasis or unintended grammatical errors,as illustrated by the examples below.
        - "So... excited!!!!"
        - "I. CAN’T. EVEN."
        - "Aww. I love it :)"

- Models: DeBERTa-v3-small for english tweets and XLM-T for spanish tweets.
- Evaluation:
    - We use the five-fold stratified cross validation technique to evaluate the model performance in the development phase. This technique involves combining the training and development datasets before dividing them into five folds (subsets) of equal size. The class distribution of the original dataset is maintained while creating the folds unlike in random five-fold cross validation. It provides a robust estimate of how well the models generalize while making the most of available data. We combine the training set and development set for each model and then divide these combined sets into five folds of equal size with consistent class distribution. Each model is then trained across all five folds, with training occurring five times—each time using a different fold as the validation set. We use 2 epochs for each training iteration due to computational limitations. The overall performance metrics generated represent a robust estimate of each model’s performance and generalization ability.
    - Metrics: Accuracy, Precision, Recall, F1

## Challenges and Future Work
It has been well studied that language expressions do not have a single and distinctly distinguishable interpretation in reality and for a highly subjective task such as sexism identification, it is important to look beyond gold labels. Each tweet in the EXIST 2024 dataset was labeled by six different annotators to ensure diverse views and looking at the various complexities of such a classification task where the natural language understanding aspect is heavily reliant on diverse cultural and social perspectives presents a difficult challenge [1]. We propose integrating the annotator information into training for soft label classification with a focus on consistency of model predictions across different model contexts for future work.
Our initial experiments with GenAI LLMs like DeepSeek, Mistral and Llama show exceptional promise with the sexism identification task but we were not able to explore it further due to computational limitations. Although classification performance and consistency of these GenAI models did not match up to the excellent performance of DeBERTa and XLMRoBERTa, our experiments indicate that using GenAI LLMs to aid and improve performance of transformer models like DeBERTa and XLMRoBERTa is a strong prospect for further research for sexism identification in social networks. Various approaches of using GenAI LLMs, such as data augmentation or as an enhancement layer on top of transformer models for refining classification show strong promise. These approaches would be useful for Tasks 2 and 3 which focus on source intention and sexism categorization respectively.