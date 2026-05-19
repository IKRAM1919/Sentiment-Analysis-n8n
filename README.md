
---

# 🧠 Sentiment Analysis Workflow (n8n + Hugging Face)

This workflow performs **automatic sentiment analysis** on a text input (e.g., a tweet) using a **Hugging Face AI model** and classifies the result into **Positive, Negative, or Neutral**.

---

## 🚀 Overview

The workflow:

1. Triggers manually
2. Loads a sample text (tweet)
3. Sends it to a Hugging Face sentiment analysis model
4. Receives sentiment scores
5. Routes the result based on confidence level

---

## 🏗️ Workflow Steps

### 1. Manual Trigger

* Starts the workflow when you click **“Execute Workflow”**

---

### 2. Input Setup (Edit Fields)

* Defines a sample text:

```text
This is the worst experience I ever had. The service is slow and completely useless. I'm very disappointed.
```

You can replace this with any dynamic input (Twitter API, form, database, etc.)

---

### 3. AI Sentiment Analysis (Hugging Face API)

* Model used:

```
cardiffnlp/twitter-xlm-roberta-base-sentiment
```

* Request type: `POST`

* Endpoint:

```
https://router.huggingface.co/hf-inference/models/cardiffnlp/twitter-xlm-roberta-base-sentiment
```

* Input:

```json
{
  "inputs": "{{$json.tweet}}"
}
```

This returns sentiment predictions with confidence scores.

---

### 4. Decision Logic (Switch Node)

The workflow evaluates the model output:

* **Positive**

  * If `score > 0.6` (first prediction)

* **Negative**

  * If `score < 0.6` (third prediction)

* **Neutral (Fallback)**

  * If no condition matches

---

## 📊 Output Example

```json
[
  { "label": "negative", "score": 0.98 },
  { "label": "neutral", "score": 0.01 },
  { "label": "positive", "score": 0.01 }
]
```

The workflow routes the result accordingly.

---

## 📸 Screenshots

### 🔄 Full Workflow Overview

![n8n Sentiment Analysis Workflow](assets/workflow.png)

> This screenshot shows the complete n8n workflow: trigger → input → AI model → decision logic.

---

## 🧩 Tech Stack

* ⚙️ n8n (Automation workflow)
* 🤖 Hugging Face Inference API
* 🧠 Transformer model: `twitter-xlm-roberta-base-sentiment`

---

## 🔧 How to Use

1. Import this workflow into n8n
2. Add your **Hugging Face API credentials**
3. Click **Execute Workflow**
4. View sentiment classification result

---

## 📌 Possible Improvements

* Connect to Twitter / Instagram / WhatsApp input
* Store results in Airtable or PostgreSQL
* Add email or Slack notifications
* Train custom sentiment model
* Add dashboard visualization

---

## 👨‍💻 Use Cases

* Social media monitoring
* Customer feedback analysis
* Brand reputation tracking
* AI-powered analytics dashboards

---

## 📜 License

MIT License — free to use and modify.

---

