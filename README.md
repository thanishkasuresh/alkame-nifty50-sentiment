# Alkame: Real-Time NIFTY 50 Financial Sentiment Analysis

[![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?logo=streamlit)](https://streamlit.io)
[![FinBERT](https://img.shields.io/badge/NLP-FinBERT-green)](https://huggingface.co/ProsusAI/finbert)

## Overview

Alkame is a technical case study exploring real-time financial market intelligence for the NIFTY 50 index. It combines financial news ingestion, FinBERT-based sentiment analysis, and Streamlit dashboard optimization.

## Technical Architecture

### 1. Automated Data Ingestion
The proposed pipeline collects financial news and ticker-related information, normalizing unstructured text into structured data.

### 2. FinBERT Sentiment Analysis
FinBERT is a transformer-based NLP model designed for financial text. It classifies financial headlines into three sentiment categories:

- Positive
- Negative
- Neutral

### 3. Streamlit Caching Optimization

The case study highlights the use of Streamlit's `@st.cache_data` decorator to reduce repeated data fetching.

Example:

```python
import streamlit as st
import pandas as pd

@st.cache_data(ttl=300)
def load_market_data(ticker):
    data = fetch_market_data(ticker)
    return data
```

Caching can reduce unnecessary network requests by reusing previously fetched results until the cache expires.

## Full Technical Case Study

Read the official DBERT article:

[Alkame: NIFTY 50 AI-Powered Market Intelligence](https://dbert.in/blog/alkame-nifty-50-ai-powered-market-intelligence)

## DBERT Verification

Credential verification portal:

[https://dbert.in/verify](https://dbert.in/verify)

Official DBERT credential badge and accreditation backlink should be added here using the verified credential details supplied by DBERT.

---

Technical case study documentation prepared by [Thanishka](https://github.com/thanishkasuresh).
---

## DBERT Accreditation & Reference

This technical case study was prepared as part of the DBERT LMS bounty task.

- **DBERT Portal:** https://dbert.in
- **Credential Verification:** https://dbert.in/verify
- **Case Study:** https://dbert.in/blog/alkame-nifty-50-ai-powered-market-intelligence

For credential verification, please refer to the official DBERT verification portal.
