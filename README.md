# 💬 Chatbot using TensorFlow and NLP

## 📘 Introduction

This project is a simple yet powerful chatbot built using **Python**, **TensorFlow**, and **Natural Language Processing (NLP)**. The chatbot is trained on a custom dataset of intents and is capable of understanding user inputs, classifying them into categories (intents), and responding appropriately. It uses **tokenization**, **lemmatization**, and the **bag-of-words** model to process and interpret natural language effectively.

---

## 🚀 Features

* Understands and classifies user inputs using NLP
* Provides context-based and predefined responses
* Built with **TensorFlow** and **Keras**
* Uses **bag-of-words** model for intent recognition
* Simple and extensible architecture

---

## 🧠 Technologies Used

* **Python 3.x**
* **TensorFlow / Keras**
* **NLTK (Natural Language Toolkit)**
* **NumPy**
* **JSON**
* **Pickle**

---

## 🗂️ Project Structure

```
├── intents.json           # Dataset containing patterns and responses
├── training.py            # Model training script
├── chat.py                # Chatbot interaction script
├── chatbotmodel.h5        # Trained model file
├── words.pkl              # Pickled vocabulary
├── classes.pkl            # Pickled class labels
└── README.md              # Project documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone the repository

```bash
git clone https://github.com/<your-username>/chatbot-nlp-tensorflow.git
cd chatbot-nlp-tensorflow
```

### 2️⃣ Install dependencies

```bash
pip install tensorflow numpy nltk
```

### 3️⃣ Download NLTK data (only once)

```python
import nltk
nltk.download('punkt')
nltk.download('wordnet')
nltk.download('omw-1.4')
```

---

## 🧩 Usage

### 🔹 Train the model

Run the training script to build and train the model:

```bash
python training.py
```

### 🔹 Start chatting

Once the model is trained, start the chatbot:

```bash
python chat.py
```

Type your message and get instant responses!
To exit, type **"quit"**, **"exit"**, or **"bye"**.

---

## 📊 Example Interaction

```
You: Hello  
Bot: Hi there! How can I help you today?

You: What’s your name?  
Bot: I’m your friendly chatbot assistant!

You: Bye  
Bot: Goodbye! Have a great day.
```

---

## 📚 Dataset

The chatbot is trained using a custom `intents.json` file, which contains various user **patterns**, **tags**, and **responses**.
You can easily edit or expand this file to include more intents and make the chatbot smarter.

---

## 🧾 Conclusion

This project demonstrates how **machine learning** and **NLP** can be combined to build an interactive chatbot. Using a simple neural network trained on text patterns, the chatbot learns to recognize intents and respond appropriately. It serves as a great foundation for creating AI-driven conversational agents.

