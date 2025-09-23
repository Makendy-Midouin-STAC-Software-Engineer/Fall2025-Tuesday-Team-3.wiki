**High-Level Context Diagram**
[Untitled Diagram.drawio](https://github.com/user-attachments/files/22501676/Untitled.Diagram.drawio)

This diagram shows the major actors (Users, Provider, Admin, Database) and the main epics (Restaurant Search & Filter, Map & Geocoding Visualization, Rankings & Insights, Data Refresh/Admin Tools). It illustrates how external actors interact with the SafeEats NYC system and how information flows.

**User Personas**
Users

In SafeEats NYC, users include NYC residents, tourists, parents, and food critics.
They want to search and filter restaurants by name, borough, or cuisine. They can view inspection grades, violations, and map visualizations. Users also benefit from rankings such as “Top 10 Safest Restaurants” or insights into common violations.

Provider (NYC DOHMH / Open Data)

The Department of Health provides the raw restaurant inspection dataset. This dataset includes grades, violations, and inspection history. The SafeEats NYC system imports, cleans, and geocodes this data so it can be visualized and searched by users.

Administrator

The administrator oversees the technical side of the system. They refresh and manage data imports, ensure geocoding accuracy, and maintain the integrity of the PostgreSQL database. Admins also troubleshoot errors and ensure that the dashboards and charts display correctly to users.

Database

The PostgreSQL database stores the cleaned inspection data. It serves as the backbone of the application, powering search, visualization, and ranking features.

**Epics**
Restaurant Search & Filter

Users can search for restaurants by name, cuisine, or borough. They can filter based on inspection grade or specific violations.

As a user, I want to search by restaurant name so that I can quickly check its inspection results.

As a user, I want to filter by grade so that I can find the safest dining options.

As a user, I want to search by cuisine and borough so that I can narrow results to my preferences.

Map & Geocoding Visualization

Users can view restaurants on a map with geocoded locations and inspection results.

As a user, I want to see nearby restaurants on a map so that I can make decisions based on location.

As a user, I want inspection grades and violations displayed visually so that I can quickly assess safety.

As a user, I want to view clusters or heat maps so that I can understand geographic patterns of violations.

Rankings & Insights

The system generates insights and ranked lists based on the data.

As a user, I want to see a “Top 10 Safest Restaurants” list so that I can choose trustworthy options.

As a user, I want to view the most common violations so that I understand recurring safety issues.

As a user, I want charts that show trends over time so that I can spot improvements or declines in restaurant safety.

Data Refresh / Admin Tools

The administrator ensures the data remains up to date and accurate.

As an admin, I want to schedule data refreshes from NYC DOHMH so that the system reflects the latest inspections.

As an admin, I want to clean and normalize incoming data so that missing or duplicate values don’t disrupt the app.

As an admin, I want to manage the database so that the search and visualization features always run smoothly.