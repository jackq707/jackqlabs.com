---
title: "Anomaly Detection for Time Series Data in IT & Telecommunications"
date: 2025-11-16
draft: false
---

### Background
In the telecommunications industry, time series data such as traffic volume,successful, unsuccessful request, failure or rejection rates, retransmissions, packet drops, discards, losses, congestion levels,result codes etc—often expressed as Key Performance Indicators (KPIs) or Quality Indicators (QIs)—play a critical role in evaluating the performance of network services. These metrics can exhibit anomalies that signal network performance degradation, potential downtime, or service quality issues.

One of the major challenges in this sector lies in the constant growth of performance indicators as technology rapidly evolves. For example, an analyst working within an Intelligent Network and Service Delivery Platform might routinely monitor around 650 high-level KPIs, expanding to several thousand at the lowest service level. Managing such a massive volume of real-time, high-frequency data using traditional monitoring methods becomes an almost impossible task.

This challenge inspired the creation of this project: leveraging Machine Learning techniques to detect anomalies in time series data across IT and telecommunications networks.

### Objectives
The goal of this project is to enhance network monitoring efficiency, minimize downtime, and enable scalable by using machine learning adaptive anomaly detection without relying on a single algorithmic approach.

### Methodology
The project implements principles of Machine Learning with a focus on robust statistical techniques, particularly the Median Absolute Deviation (MAD) method for dynamic, short and long-term thresholds.

Key characteristics of the MAD approach:
- It serves as a robust alternative to the traditional Z-Score method and is highly effective for outlier-resistant time series processing.
- It performs efficiently at scale (O(n) per KPI) and is particularly accurate for univariate metrics like traffic or retransmissions, achieving over 90% accuracy even with skewed data (as convinced by multiple IEEE studies).
- Rather than fully relying on complex models such as autoencoders, the method leverages data-driven adaptation—such as rolling medians—achieving real-time responsiveness and scalability across hundreds of KPIs without the need for retraining.

### Scope and Workflow
The current implementation focuses on daily time series data covering about 600 performance indicators. For datasets with higher temporal granularity (e.g., hourly trends), specialized techniques are required to handle cyclic behavioral patterns—covered separately in another project.

This project was developed in Python, utilizing several core libraries:
- Pandas for data manipulation.
- SciPy for statistical computations including MAD calculations.
- Matplotlib for visualization.
- Tkinter or Streamlit for the user interface.

The overall workflow consists of:
- Data Preparation and Preprocessing – including cleaning and feature engineering.
- Model Selection and Training – focused on univariate, unsupervised learning methods.
- Anomaly Detection and Labeling.
- Detection Report Generation.

### Results and Evaluation
- The project has been running in production environments for several years with proven accuracy exceeding 96% and a very low false positive rate, which can be further fine-tuned.
- The system is easily scalable to support larger indicator sets and additional data sources.

### Bringing the Project into Production
When deploying anomaly detection in a production environment, there are several approaches to consider, but the most recommended is integrating the solution directly with your performance indicator database, automated alert or notification systems, and ticketing platforms. Further development can include linking it to business intelligence applications, allowing for comprehensive and visualize network monitoring. 

As part of this project, I’ve packaged the solution as a desktop application, which I use here to demonstrate how anomaly detection can be performed rapidly and efficiently for hundreds (600 plus) IT and Telecom network performance indicators. Here’s how the tool works:

1. The first step is preparing your dataset in an Excel or flat file containing daily values for each indicator, ideally covering at least the past 30 days.
   - For this demo, I use 45 days of daily data to capture recent trends and two weeks from the previous month.
   - The main graphical user interface of the tool looks like:

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/demoGUI-01.png" alt="Main GUI" style="display: block; margin: 0 auto; width: 70%; max-width: 560px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>Main GUI of Anomaly Detection Tools</em></p>
</div>

2. The tool processes the dataset alongside several reference files as input. Once everything is ready, the user simply presses a button to run anomaly detection.
   - When complete, the tool provides a list of performance indicators that registered anomalies on the latest day.
   - To ensure confidentiality, I anonymize KPI names, as real production KPIs are usually quite lengthy. Using generic KPI names sometimes affects window layout proportions, as you can see below.

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/demoGUI-02.png" alt="Main GUI" style="display: block; margin: 0 auto; width: 70%; max-width: 560px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>List of Anomalous Performance Indicator</em></p>
</div>

3. For each detected anomaly, the application presents comprehensive trend visualizations—including comparisons against global, local, and dynamic thresholds, and the same KPI’s value from the same weekday last week.
   - Note that, absent external disruptions, telecom data trends are typically similar from one week to the next.
   - Simply click the KPI name from the anomaly list to view its detailed chart. Here’s an example:

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/chart_01.png" alt="Second Window" style="display: block; margin: 0 auto; width: 90%; max-width: 450px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>KPI_Number_192 - Detected Anomaly on Success Rate KPI</em></p>
</div>

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/chart_02.png" alt="Second Window" style="display: block; margin: 0 auto; width: 90%; max-width: 450px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>KPI_Number_512 - Detected Anomaly on Failure Rate KPI</em></p>
</div>

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/chart _03.png" alt="Second Window" style="display: block; margin: 0 auto; width: 90%; max-width: 450px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>KPI_Number_200 - Detected Anomaly on a Downward trends KPI</em></p>
</div>

4. In the final window, users can generate a PDF report that highlights all anomalous KPIs for the previous day. This report can be shared with the performance analysis team, helping them immediately focus on issues and formulate effective solutions.

<div style="text-align: center; margin-top: 20px;">
  <img src="/images/savetopdf.png" alt="Reporting" style="display: block; margin: 0 auto; width: 100%; max-width: 500px; height: auto; border: 1px solid #ddd; border-radius: 8px; margin-bottom: 20px;">
  <p><em>Generate Final Report</em></p>
</div>



If the explanation above still doesn’t fully illustrate how the anomaly detection process works in the desktop app I built, take a look at the short demo video below for a clearer, step-by-step view.

<div style="text-align: center; margin-top: 40px;">
  <video controls style="display: block; margin: 0 auto; width: 100%; max-width: 800px; height: auto; border: 1px solid #ddd; border-radius: 8px;">
    <source src="/videos/Andt-Demo.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <p><em>Demo video Anomaly Detection Tool (HD)</em></p>
</div>


### References
This project draws inspiration from several academic and industrial research works:

1. Cellular KPI Anomaly Detection with GAN and Time Series Decomposition (IEEE ICC 2022); MAD efficiency for telecom point/segment anomalies with over 90% accuracy.
   https://oar.a-star.edu.sg/storage/3/3r8k6kkodv/icc2022-cameraready.pdf

2. Classification of Anomalies in Telecommunication Network KPI Time Series (arXiv); Focuses on adaptive thresholds like dynamic MAD windows for real-world accuracy.
   https://arxiv.org/abs/2308.16279

3. Artificial Intelligence Advances in Anomaly Detection for Telecom Networks (Springer); Demonstrates MAD’s robustness across large-scale, noisy multivariate data.
   https://link.springer.com/article/10.1007/s10462-025-11108-x

4. Advances in Time-Series Anomaly Detection: Algorithms, Architectures, and Interpretability (HAL-Inria)
   https://inria.hal.science/hal-05218929v1/file/kdd_survey.pdf

5. A Hybrid Model for BGP Anomaly Detection Using Median Absolute Deviation and Machine Learning (IEEE)
   https://ieeexplore.ieee.org/document/10930348


