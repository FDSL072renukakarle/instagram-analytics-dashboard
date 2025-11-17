Instagram Analytics Dashboard

A Python-based Instagram post analytics tool with secure login, data extraction, and real-time visual insights.

🔍 Overview

Instagram Analytics Dashboard is a lightweight yet powerful tool built using Python, Instaloader, Tkinter (GUI), and Matplotlib.
It allows users to log in to Instagram, fetch recent post metrics, and instantly visualize engagement trends through dynamic graphs.

This project demonstrates practical integration of:

API-less Instagram scraping

GUI development

Data processing

Live chart visualization

Ideal for learning, academic submissions, or showcasing Python skills.

🚀 Key Features
🔐 Secure Instagram Login

Authenticates using Instaloader’s session-based login

Mobile-like User-Agent for higher reliability

 Automated Post Fetching

Fetches real-time Instagram post data:

Likes

Comments

Post ID

Caption preview

 Real-Time Analytics

Automatically generates:

Likes Trend Graph

Comments Trend Graph

Graphs update based on your fetched posts—zero manual input.

 Clean Tkinter GUI

Simple, intuitive, beginner-friendly interface

Fetch and analyze with just one click

Live output display for post details

🛠 Tech Stack
Component	Technology
Backend	Python
Scraper	Instaloader
GUI	Tkinter
Charts	Matplotlib
Notebook	Jupyter Notebook
 Installation

Install required dependencies:

pip install instaloader
pip install matplotlib


Tkinter comes pre-installed with Python on most systems.

How to Run
1. Open Project

Launch Anaconda

Open Jupyter Notebook

Run: instagram_analytics.ipynb

2. Enter Inputs

In the GUI:

Instagram Username

Instagram Password

Number of posts to analyze

3. Fetch Data

Click Fetch Posts
The app will:

Log in

Fetch your recent posts

Display details in the output panel

4. View Analytics

Once fetching is complete:

A Likes graph pops up

A Comments graph pops up

Both graphs represent real-time data from your account.

📊 Sample Output
Post 1:
Post ID: 123456789
Likes: 248
Comments: 12
Caption: Exploring new places...
----------------------------------------


Graphs generated:

Likes vs Post Number

Comments vs Post Number

Project Structure
InstagramAnalytics/
│-- instagram_analytics.ipynb
│-- requirements.txt
│-- README.md
│-- screenshots/

Important Notes

Instagram may temporarily block rapid/ repeated logins.

Password is never saved — only used for session login.

Share/Repost data is not accessible (Instagram limitation).

Avoid scraping too many posts at once.

Future Enhancements

Embedded Matplotlib charts inside Tkinter window

Export analytics to CSV / Excel / PDF

Support for Reels-specific insights

Multi-account switching

Dark mode UI

 Author

Renuka Karle
Computer Engineering Student
Instagram Analytics Tool — 2025
