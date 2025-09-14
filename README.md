# WhatsApp Chat Analyzer

Interactive Python project to analyze WhatsApp chats and extract insights on user behavior and communication patterns.

## Overview
This project allows users to upload WhatsApp chat files and visualize various statistics such as total messages, most active users, timelines, commonly used words, and emoji usage. It turns raw, unstructured chat data into meaningful insights through an interactive dashboard.

## Problem Statement
WhatsApp chat exports are messy and unstructured, making it difficult to understand patterns like user activity, frequently used words, and communication trends. This project solves this by preprocessing the data and visualizing key insights.

## Dataset
The project uses WhatsApp chat export files (`.txt`) as input, which contain messages, timestamps, and user information.

## Tools and Technologies
- Python  
- Pandas  
- Regex  
- Matplotlib & Seaborn  
- WordCloud  
- Emoji  
- Streamlit  

## Methods
1. **Data Preprocessing:** Clean and structure chat data using Regex and Pandas. Extract features like date, time, user, and message content.  
2. **Analysis Functions:** Calculate stats like total messages, words, media, links, most active users, common words, and emoji usage.  
3. **Visualizations:** Generate timelines, activity maps, word clouds, and emoji charts using Matplotlib, Seaborn, and WordCloud.  
4. **Interactive Dashboard:** Build Streamlit dashboard to explore chat statistics for individual users or the whole group.

## Key Insights
The project provides meaningful insights from raw WhatsApp chat data:

- **Most active users:** Identify who participates the most in chats.  
- **Busiest days and months:** Visualize periods of high activity.  
- **Commonly used words and emojis:** Discover frequently used language and expressions.  
- **Communication patterns over time:** Understand trends and behavior through timelines and activity maps.  

The **Streamlit dashboard** displays:  
- Top statistics (messages, words, media, links)  
- Monthly and daily timelines  
- Activity maps (weekly/monthly)  
- Most common words and word cloud  
- Emoji analysis  

---

## Conclusion
The project successfully converts messy WhatsApp chat data into actionable insights. The interactive dashboard makes it easy to explore chat behavior, understand communication patterns, and identify trends, helping users analyze group or personal chats effectively.


## Author & Contact
**Ishant Katiyar**  
Email: ishantkatiyar68@gmail.com  
Linkedin: https://www.linkedin.com/in/ishantkatiyar/
