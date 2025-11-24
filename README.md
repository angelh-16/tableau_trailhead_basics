# HHA507 Assignment 6: Tableau Trailhead Modules & Data Storytelling Viz

## Overview
Complete two Tableau Trailhead modules asynchronously and submit proof of completion plus a simple Tableau Public visualization via GitHub.

## Required Modules

1. **Data Storytelling with Tableau Public** (Approx. 50 minutes) :contentReference[oaicite:0]{index=0}  
   <https://trailhead.salesforce.com/content/learn/modules/data-storytelling-tableau-public>

2. **The Tableau Data Model** (Approx. 35 minutes) :contentReference[oaicite:1]{index=1}  
   <https://trailhead.salesforce.com/content/learn/modules/the-tableau-data-model>

![screenshot](images/modules.png) 

## Tableau Public Visualization
I used the Great British Baking Show example, showing the relationship between gender of bakers and those who did well.

URL: [link](https://public.tableau.com/views/GreatBritishBakeOffGendervsDidWell/Sheet2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

![screenshot](images/tpv1.png) 
![screenshot](images/tpv2.png) 

## Reflection
 - **Data Storytelling:**  
One principle or best practice from *Data Storytelling with Tableau Public* that I found important was providing context. In the Great British Baking Show provided in the module, included the season, network, and host changes. It was good that the module explained the show that I never watched. Background information made the visualization easier to understand and helped me interpret the data, see patterns, and know the story behind the numbers instead of just numbers.

- **Data Model:**  
One key concept from *The Tableau Data Model* using relationships to connect multiple tables and configuring them properly with one or more clauses. In the Great British Baking Show example, tables like Episodes, Seasons, ChallengeBakes, Bakers, and Outcomes were related rather than combined immediately. Relationships keep the data flexible and preserve each table’s level of detail. Adding multiple relationship clauses ensures that data aligns correctly across tables which is important for real-world datasets to avoid errors, misaggregation, and misleading insights.

- **Healthcare Scenario:**  
A brief healthcare-specific example where using Tableau’s data model and visual storytelling would be useful is tracking patient outcomes across multiple tables such as diagnoses. Tableau can help keep track of diagnoses, lab results, medications and length of stay through connecting these tables through relations in the data model and show a visual showing the trends and patterns. This allows providers to make data-driven decisions, identify high-risk patients, and improve overall quality of care.