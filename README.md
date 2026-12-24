# Wei Zhihang

Computer Science undergraduate at Universiti Kebangsaan Malaysia (UKM). I’m looking for internship opportunities in NLP, machine learning and data engineering.

My final-year project asks how much of a speaker’s tone survives translation between English and Chinese. I work on both the modeling and the software around it, from training a sentiment classifier to testing how an API handles mixed-language batches.

## Selected projects

### [Sentiment-aware translation](https://github.com/zh1hang/sentiment-aware-mt) · Python, PyTorch, Transformers, FastAPI

A CNN estimates sentiment and a learned projection conditions MarianMT’s encoder. The service groups segments by translation direction and restores the original order. I evaluate translation quality and sentiment consistency separately.

[Inference pipeline](https://github.com/zh1hang/sentiment-aware-mt/blob/main/app/services/pipeline.py) · [Fusion layer](https://github.com/zh1hang/sentiment-aware-mt/blob/main/app/services/fusion.py) · [Batch tests](https://github.com/zh1hang/sentiment-aware-mt/blob/main/tests/test_batch_performance.py)

### [Hotel front desk assistant](https://github.com/zh1hang/hotel-front-desk-assistant) · Flask, scikit-learn

A guest can ask about breakfast, room rates or housekeeping. Rules handle predictable requests. A TF-IDF classifier with logistic regression handles variations in phrasing. The repository includes a fictional hotel, training examples and a local web demo.

### [Machine learning experiments](https://github.com/zh1hang/cs-projects/tree/main/machine-learning) · pandas, scikit-learn, statsmodels

Compare six classifiers with cross-validation or inspect multicollinearity in a housing regression. Both examples run with locally generated synthetic data.

### [SweetDial](https://github.com/zh1hang/sweetdial-android) · JavaScript, Python, Android

An on-device queue for consent-based follow-ups. Simulated tests cover duplicate entries, interruptions and transitions between calls without dialing a phone.

## Data engineering

In a university bookstore project, I worked with a pipeline that lands raw records in object storage, separates invalid rows and builds sales facts and dimensions in PostgreSQL with dbt. The project also covers Airflow orchestration and semantic search over reviews. The course repository is private.

[More work in Java, C++ and Python](https://github.com/zh1hang/cs-projects)
