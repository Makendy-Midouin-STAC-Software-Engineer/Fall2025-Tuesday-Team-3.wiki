**High-Level Context Diagram**
[Untitled Diagram.drawio](https://github.com/user-attachments/files/22501676/Untitled.Diagram.drawio)

This diagram shows the major actors (Users, Provider, Admin, Database) and the main epics (Restaurant Search & Filter, Map & Geocoding Visualization, Rankings & Insights, Data Refresh/Admin Tools). It illustrates how external actors interact with the SafeEats NYC system and how information flows.

# User Personas

## User
In our program, users are NYC residents and visitors who want to check restaurants' information about food safety and inspections. Users can search restaurants by name, cuisine, or borough. They can view inspection grades, violations, and historical data. Users can also explore maps and charts to better understand food safety trends.

## Restaurant
Restaurants can claim their page on our platform. By signing up for a business account, they will be able to provide users with updated information such as business hours, cuisine type, photos, and announcements. Restaurants can also view customer ratings and food safety trends related to their establishment, helping them address concerns and highlight improvements.

## Administrator
The administrator ensures that the system runs smoothly and that datasets remain accurate. The admin can refresh or re-upload inspection data from NYC DOHMH, maintain the database, and monitor flagged or incorrect entries. Administrators also manage accounts (e.g., restaurant owners requesting edits) and moderate any inappropriate content such as misleading information or comments.  

---

# Epics

## Restaurant Search & Filter – User
Users can search restaurants quickly and filter by borough, cuisine type, or grade. They can view detailed inspection results.

- As a user, I want to search for restaurants by name so that I can quickly check their safety records.  
- As a user, I want to filter by cuisine or borough so that I can narrow down options that fit my needs.  
- As a user, I want to view detailed inspection results so that I can make an informed dining choice.  

## Map & Geocoding Visualization – User
Users can view restaurants on an interactive map, with inspection grades and violations displayed.

- As a user, I want to see nearby restaurants on a map so that I can find safe dining options near me.  
- As a user, I want color-coded grades on the map so that I can quickly compare food safety.  
- As a user, I want to click on a restaurant’s map pin to see its inspection history.  

## Rankings & Insights – User
Users can explore insights and rankings such as “Top 10 safest restaurants” or “Most common violations.”

- As a user, I want to see ranked lists of top-rated safe restaurants so that I can choose better dining options.  
- As a user, I want to see charts of common violations so that I understand health risks.  
- As a user, I want to track trends over time so that I can see which restaurants are improving or declining.  

## Data Refresh & Admin Tools – Provider/Admin
Admins and data providers manage the backend dataset, keeping it up-to-date and accurate.

- As an admin, I want to refresh inspection data from NYC DOHMH so that the system stays current.  
- As an admin, I want to verify restaurant owner edit requests so that only correct data is displayed.  
- As an admin, I want to monitor flagged or missing data so that errors are resolved quickly.  
