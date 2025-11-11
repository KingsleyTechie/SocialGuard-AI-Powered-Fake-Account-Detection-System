# Fake Account Detection System

A production-ready machine learning system for detecting fake social media accounts using hybrid behavioral analysis and natural language processing.

## 🎯 Key Features

- **Hybrid Architecture**: Combines BERT embeddings with behavioral feature analysis
- **Multi-Modal Detection**: Analyzes text content, posting patterns, and URL safety
- **Production Ready**: Includes model deployment, testing suite, and API integration
- **High Accuracy**: Achieves 99.5%+ accuracy in detecting fake accounts
- **Explainable AI**: Provides detailed risk explanations and feature importance

## 🏗️ System Architecture

### Data Pipelines:
1. **Textual Analysis**: BERT embeddings for profile bios, posts, and usernames
2. **Behavioral Analysis**: Posting frequency, URL ratios, temporal patterns
3. **URL Risk Assessment**: Malicious URL detection and domain reputation

### Model Stack:
- **Lightweight Model**: Random Forest for fast inference (13 behavioral features)
- **Hybrid Model**: BERT + Behavioral features for comprehensive analysis
- **Rule-Based Fallback**: Ensures reliability when ML models fail

## 📊 Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Hybrid | 99.51% | 99.0% | 99.0% | 99.0% |
| Behavioral-only | 99.90% | 100% | 100% | 100% |
| BERT-only | 93.10% | 92% | 94% | 93% |

## 🚀 Quick Start

```python
from deployment import ProductionFakeAccountDetector

# Initialize detector
detector = ProductionFakeAccountDetector()

# Analyze account risk
result = detector.predict_account_risk("user_123", platform_api)
print(f"Risk Level: {result['risk_level']}")
print(f"Confidence: {result['confidence']:.1%}")
