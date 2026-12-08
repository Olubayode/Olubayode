# Ebenezer Olubayode

**PhD student & biomechanics researcher · Instructor of record · Data scientist, analyst & machine learning developer**

I’m a PhD student at **Texas State University**, where I research human movement at the **Center for Health and Human Performance Science**. I also serve as instructor of record for **Statistical Applications in Exercise Science**.

I grew up in Nigeria, where I rarely encountered baseball. I discovered the game through statistics and became curious about the patterns hidden in a swing or a pitcher’s delivery. After earning my B.S. in Physiology at the University of Ibadan, I moved to the U.S. to pursue an M.S. in Sports Data Analytics at the University of Oklahoma. That path still shapes the questions I ask about how athletes move, perform, and stay healthy.

Today I use biomechanics, sabermetrics, and applied AI to study athletic performance and injury prevention. I also build machine learning models and data tools for digital health, healthcare, marketing, and business. At **Hawk-Eye Innovations**, I operate live player-tracking systems and use **KinaTraX markerless motion capture** to collect 3D movement data for pitching and hitting analysis.

[Tableau portfolio](https://public.tableau.com/app/profile/ebenezer.olubayode/vizzes) · [LinkedIn](https://www.linkedin.com/in/ebenezer-olubayode-7a1a8a136/) · [Email me](mailto:Olubayodeeben@gmail.com)

## Research interests

- **Movement science** — Human movement biomechanics, rehabilitation biomechanics, and neuromuscular movement control.
- **Measurement** — Motion capture and wearable technology in sports.
- **Applications** — Injury prevention strategies, data-driven sports science, and sports performance optimization.

## Project showcase

### PitchPerfectAI | Real-time pitching biomechanics

I built a computer vision prototype that overlays joint landmarks, angles, angular speed, and pitching phase on video. The research explores how immediate feedback could support coaches and athletes studying pitching mechanics and injury risk.

<p>
  <a href="https://sabr.box.com/shared/static/8d242oh31g7e6mhvpazth298co018btv.pdf"><img src="assets/mediapipe-pose-landmarks.jpg" width="48%" alt="MediaPipe diagram identifying 33 pose landmarks"></a>
  <a href="https://sabr.box.com/shared/static/8d242oh31g7e6mhvpazth298co018btv.pdf"><img src="assets/pitchperfectai-dashboard.jpg" width="48%" alt="PitchPerfectAI demo tracking joint angles and angular speed during the stride phase"></a>
</p>

*Left: MediaPipe pose landmarks. Right: the PitchPerfectAI tracking overlay during a pitching demonstration. Both visuals appear in my SABR 53 research poster.*

[Full research poster (PDF)](https://sabr.box.com/shared/static/8d242oh31g7e6mhvpazth298co018btv.pdf) · [SABR poster session](https://sabr.org/convention/sabr53-posters) · [Ohio State symposium abstracts and posters](https://ibrc.osu.edu/2025-manuscripts-posters/)

### Curiosity-driven work | What do two-strike swings look like?

I used unsupervised clustering to explore whether hitters with at least 100 two-strike swings naturally group by **mean bat speed** and **mean swing length** in MLB Statcast data. The exploratory analysis used only those two mechanics measures. The group names describe the swing profiles.

The analysis surfaced three swing profiles: **Contact (19.5%)**, **Balanced (59.2%)**, and **Power (21.3%)**. In related research, I used Bayesian modeling to examine how bat speed and swing length relate to the probability of fouling off a two-strike pitch.

<p>
  <a href="https://raw.githubusercontent.com/Olubayode/SSAC_Research_Paper/main/unsupervised.png"><img src="https://raw.githubusercontent.com/Olubayode/SSAC_Research_Paper/main/unsupervised.png" width="41.59%" alt="Statcast bubble chart of Contact, Balanced, and Power hitter clusters"></a>
  <a href="assets/two-strike-validation-curves.jpg"><img src="assets/two-strike-validation-curves.jpg" width="54.41%" alt="Figure 1. Validation ROC curve with AUC 0.59 and precision–recall curve with average precision 0.50"></a>
</p>

*Left: two-strike hitter clusters. Right: Figure 1 from the SSAC research paper, showing the validation ROC and precision–recall curves.*

[LinkedIn post](https://lnkd.in/p/g2NrnDpG) · [SSAC research repository](https://github.com/Olubayode/SSAC_Research_Paper) · [CSAS analysis notebook and figures](https://github.com/Olubayode/CSAS-Data-Challenge) · [Conference abstract, session 16](https://statds.org/events/csas2025/sessions.html) · [SABR slides and audio](https://sabr.org/convention/sabr53-presentations)

## Sports science & performance analytics

- **Oklahoma Softball** — Built lineup models, matchup simulations, and game-day dashboards to help coaches evaluate options. [Lineup dashboard code](https://github.com/Olubayode/Best-Lineup-FinderOU) · [Streamlit app code](https://github.com/Olubayode/ou-softball-streamlit)
- **Bayesian baseball analysis** — Shared the modeling notebook and environment for my thesis work. [Thesis repository](https://github.com/Olubayode/Bayesian-Analysis-Baseball)
- **PitchPerfectAI** — Shared research materials, pitching phase data, and a tracking demo. [Biomechanics project repository](https://github.com/Olubayode/PitchPerfectAI_Biomechanics)

## Business, marketing & applied AI

### Life Time | Economic Impact Study Visualization

I designed Tableau dashboards for a University of Oklahoma study funded by Life Time, covering endurance events such as the Sea Otter Classic, Chicago Half Marathon, and Unbound Gravel. The views let readers explore where attendees came from, spending by event and income, and participant engagement.

<p>
  <a href="assets/life-time-attendee-economic-impact.png"><img src="assets/life-time-attendee-economic-impact.png" width="48%" alt="Life Time dashboard showing $119.8 million in total economic impact from non-local attendees across five events"></a>
  <a href="https://public.tableau.com/views/TheEconomicImpactStudyVisualization/IncomeandSpendingVisualsIncludingParticipantEngagement"><img src="https://public.tableau.com/views/TheEconomicImpactStudyVisualization/IncomeandSpendingVisualsIncludingParticipantEngagement.png?:showVizHome=no" width="34.45%" alt="Life Time dashboard showing spending by income and participant engagement by event"></a>
</p>

[Income, spending, and participant engagement dashboard](https://public.tableau.com/views/TheEconomicImpactStudyVisualization/IncomeandSpendingVisualsIncludingParticipantEngagement)

- **Datavault AI** — Built a FastAPI backend that answers natural-language questions about CSV data and returns insights, tables, and chart specifications. [Backend repository](https://github.com/Olubayode/datavault-ai-backend)
- **Marketing and customer analytics** — Modeled campaign response and explored engagement patterns in social media data. [Campaign response model](https://github.com/Olubayode/sapa_model) · [Social media engagement study](https://github.com/Olubayode/Social_Media_Engagement_Analysis)
- **Business intelligence** — Built Tableau analyses for customer service and e-commerce. [Tableau project repository](https://github.com/Olubayode/Tableau-Projects-)

## Healthcare & assistive technology

- **ReHboX digital therapeutics** — Co-founded ReHboX and led technical development for personalized exercise-based therapy. [Digital therapeutics notebook](https://github.com/Olubayode/AI-Powered-for-Digital-Therapeutics-) · [Deep Learning Indaba poster showcase](https://deeplearningindaba.com/2022/indaba/posters/)
- **Assistive computer vision** — Led the development of a wearable vision-assistance prototype during my training at Robotics and Artificial Intelligence Nigeria. [Artificial Vision repository](https://github.com/Olubayode/Artificial-Vision)
- **Health insurance analytics** — Used regression to explore health insurance charges. [Analysis notebook](https://github.com/Olubayode/Health-Insurance-Analysis-and-Regression-Modelling)

## Research, teaching & live sports

- **Doctoral research** — Biomechanics at Texas State University’s Center for Health and Human Performance Science, with an interest in human movement, performance assessment, and injury prevention.
- **Teaching** — Instructor of record for Statistical Applications in Exercise Science. At the University of Oklahoma, I previously taught Beginning Weight Training and Individual Fitness to 229 students across four semesters.
- **KinaTraX System Operator, Hawk-Eye Innovations (February 2026–present)** — Support live player tracking in professional baseball and basketball. In baseball, I operate KinaTraX to capture 3D pitching and hitting mechanics, monitor camera feeds and system status, troubleshoot issues during games, and verify player labels, event timing, and session metadata. I complete postgame quality checks and reporting so the data can be used for performance analysis and biomechanics research.

## Media & recognition

- **Billy Bean Award (December 2025)** — Awarded by Major League Baseball’s Office of the Commissioner for leadership and impact in supporting inclusion and excellence in professional baseball and analytics.
- **Texas Monthly** — Featured me discussing my pitching biomechanics poster and cited my study of bat speed and swing length. [Read the feature](https://www.texasmonthly.com/arts-entertainment/baseball-geek-heaven-sabr-irving/)
- **SABR 53** — Received the 2025 SABR Convention Poster Presentation Award for *Real-Time Biomechanical Feedback for Injury Prevention in Baseball Pitching*. [Read the award announcement](https://sabr.org/latest/sabr-53-jason-a-schwartz-ebenezer-olubayode-win-2025-convention-presentation-awards/)
- **CSAS MLB Data Challenge** — Graduate finalist at the 2025 symposium held at Yale University. [Conference listing](https://statds.org/events/csas2025/) · [American Statistical Association announcement](https://community.amstat.org/discussion/re-2025-connecticut-sports-analytics-symposium-data-challenge-4)

<p>
  <a href="https://sabr.org/latest/sabr-53-jason-a-schwartz-ebenezer-olubayode-win-2025-convention-presentation-awards/"><img src="https://sabrweb.b-cdn.net/wp-content/uploads/2025/06/SABR53-Ebenezer-Olubayode-Scott-Bush-705x558.jpg" alt="Ebenezer Olubayode standing with Scott Bush at SABR 53" width="47%"></a>
  <a href="https://www.flickr.com/photos/sabr-photos/54618474523/"><img src="https://live.staticflickr.com/65535/54618474523_3e58824594.jpg" alt="Ebenezer Olubayode presenting at the lectern at SABR 53" width="49%"></a>
</p>

*Left photo via SABR’s convention award announcement. Right photo via SABR’s Friday convention album.*

### SABR Analytics Conference & MLB spring training

As one of four 2025 SABR Yoseloff Scholars, I attended the SABR Analytics Conference in Phoenix, Arizona. During the trip, I visited spring training facilities and met MLB professionals from the Texas Rangers, Los Angeles Angels, Cincinnati Reds, Athletics, and Chicago Cubs. I’m grateful to Scott Bush and Scott Carter at SABR and to Tyrone Brooks at MLB for helping me build relationships in baseball.

### Additional honors & professional recognition

- **2025** — SABR Nanar and Anthony Yoseloff Foundation Scholarship. Rod Herriott Award nominee and research honorarium recipient at the Injury Biomechanics Research Conference. Faculty-nominated Society for Collegiate Leadership & Achievement honor.
- **2024** — Selected for the MIT Sloan Sports Analytics Conference Mentorship Program and SponsorUnited’s SponsorUniversity program.
- **2021** — Data Science Nigeria AI Bootcamp finalist.

## Areas of expertise & technical skills

- **Motion capture and instrumentation** — Hawk-Eye, KinaTraX, Vicon 3D motion capture, Delsys Trigno Avanti EMG/IMU, MotionMonitor, force plates, and inertial measurement units (IMUs).
- **Biomechanics and human performance** — 3D kinematics and kinetics, gait analysis, anatomical landmark identification, sensor placement, EMG data collection, and ground reaction force analysis.
- **Data science and analytics** — Statistical modeling, Bayesian analysis, causal inference, unsupervised clustering, time-series analysis, forecasting, and business intelligence. Tools include SPSS, MATLAB, pandas, NumPy, and PyMC.
- **Machine learning and applied AI** — Predictive modeling, deep learning, computer vision, pose estimation, natural language processing, recommender systems, and model deployment. Libraries include scikit-learn, PyTorch, Keras, TensorFlow, OpenCV, MediaPipe, and NLTK.
- **Data visualization and reporting** — Tableau, Excel, Matplotlib, Plotly, and Sweetviz.
- **Programming, development, and workflows** — Python, R, SQL, MySQL, Git, Linux, Databricks, dbt, Django, REST APIs, Requests, FastAPI, and Streamlit.
- **Applications and platforms** — Anaconda, Adobe applications, AWS, .NET Framework, and Windows.
- **Cross-sector applications** — Sports performance, biomechanics, digital health, healthcare analytics, customer behavior, marketing, and business reporting.
- **Professional skills** — Communication, organization, report writing, critical thinking, decision-making, problem-solving, and time management.

## What I’m reading

<p>
  <a href="assets/books/baseball-sports-medicine.jpg"><img src="assets/books/baseball-sports-medicine.jpg" width="23%" alt="My copy of Baseball Sports Medicine"></a>
  <a href="assets/books/sport-analytics.jpg"><img src="assets/books/sport-analytics.jpg" width="23%" alt="My copy of Sport Analytics"></a>
  <a href="assets/books/sport-management.jpg"><img src="assets/books/sport-management.jpg" width="23%" alt="My copy of Principles and Practice of Sport Management"></a>
  <a href="assets/books/sports-economics.jpg"><img src="assets/books/sports-economics.jpg" width="23%" alt="My copy of A Short Course in Sports Economics"></a>
</p>

I enjoy reading about how data shapes decisions in sport, from a pitcher’s mechanics to the economics of a major event.

**Just picked up**

- *Baseball Sports Medicine*, edited by Christopher S. Ahmad and Anthony A. Romeo. I’m looking forward to connecting its clinical perspective on baseball injuries with my research in biomechanics and injury prevention.

**From my 2023 reading list**

- *Sport Analytics: A Data-Driven Approach to Sport Business and Management*, edited by Gil Fried and Ceyda Mumcu. It helped me see how performance data can inform decisions and inspired my work on baseball pitching.
- *Principles and Practice of Sport Management* by Lisa Pike Masteralexis and Mary A. Hums. Its coverage of ethics, law, marketing, and finance made me think about how culture, fashion, and entertainment can introduce sports to new audiences.
- *A Short Course in Sports Economics* by Brad R. Humphreys. It helped me understand how teams and events generate revenue and how their economic effects extend into host communities.

I’m always interested in book recommendations on sports analytics, biomechanics, and sports business. [Email me](mailto:Olubayodeeben@gmail.com) if you have one to share.
