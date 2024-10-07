Welcome to the tabu-app wiki!

# About Tabu
Tabu.hr is an online platform for salary comparison, currently focused on Croatian IT.

We want to make things right. We believe in compensation based on performance, not negotiation skills.

Tabu uses Typeform to gather the data provided by individual users, analyzes them in Google BigQuery, and visualizes them in Google Looker Studio.

Lean more at <https://tabu.hr>.

# This project
This project was born on Tabu's Community Discord server, because some community members answered the call to work on an application for individuals, by individuals, so that we can move away from horrible UX on Looker Studio.

## What problem are we solving and what are we trying to achieve?
Individual users of Tabu are having troubles using the current system to see their data.

The problems lie in Looker Studio, which has limited functionality and is not responsive, since it was never meant to be used for something like this.

The goal of this project is to create a **web application** that can be accessed via Internet browsers on both widescreen displays and mobile devices.

The term **“application”** is used to describe the resulting web pages - not necessarily a mobile application.

The main goal of the new application is increasing user experience. To achieve this, the application must be responsive and follow other industry standards.

This project will not result in a mobile application that can be downloaded from the respective application store.

## Current system
Tabu.hr is built and hosted on Webflow, a cloud-based web development platform. Users submit their data through a Typeform form, which is hosted by Typeform. Upon submission, the data is automatically transferred to a Google Sheet stored in the tabu.hr Google Cloud Account. From there, the data is loaded into Google BigQuery, also within the same Google Cloud environment, where it is structured for further analysis.

In Google BigQuery, the data undergoes multiple levels of analysis and processing using SQL queries. Once processed, the data is made accessible through Google BigQuery views, which expose the relevant insights to Google Looker Studio. Google Looker Studio serves as the front-end reporting tool, allowing data to be visualized and accessed. Users log in to Google Looker Studio to view and interact with their personalized data visualizations.