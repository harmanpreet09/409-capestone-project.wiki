# Location-Based API filtering
### Description
The location-based filtering feature allows users to refine their search results by selecting specific locations, pet breeds, sizes, and ages. This feature enhances user experience by making it easier to find pets that match user preferences in specific geographic areas.

### Research Overview
To implement this feature, research was conducted on RESTful API practices, handling frontend-backend integration, and managing dynamic user inputs.

### Key Research Areas

* RESTful API Development: Understanding RESTful API conventions for creating endpoints to retrieve filtered data from the database.
* Frontend and Backend Communication: Learning to handle client-server interactions using JavaScript fetch requests and Node.js endpoints.
* Dynamic UI Updates: Exploring methods to dynamically update the UI based on real-time data without reloading the page.

### Key Learning Outcomes

* RESTful API Development: Created a /api/locations endpoint to fetch location data from the database, enabling dynamic filtering.
* Frontend-Backend Integration: Integrated location data with pet listings, facilitating refined searches based on user-selected criteria.
* Real-Time User Feedback: Implemented functionality to display real-time feedback to users, showing matching pets or an alert if no results are found.

### Implementation Insights

* Location Endpoint Creation: Researched methods to set up a flexible /api/locations endpoint to retrieve location data from the database, improving the user experience.
* Dynamic Dropdown Population: Used JavaScript in browsepet.js to dynamically populate the location dropdown with data fetched from the backend.
* Filtering Results: Captured user-selected filters and sent them to the backend to retrieve filtered pet listings, displayed in real-time.

# Application Status Tracking

### Description
The application status tracking feature allows authenticated users to view the status of their adoption applications, providing transparency and real-time updates on application progress.

### Research Overview
This feature required knowledge of protected routes, user authentication, and frontend storage solutions like session storage. Research focused on maintaining user authentication across sessions and ensuring secure access to protected routes.

### Key Research Areas
* Authentication and Authorization: Reviewed techniques for securing routes to ensure only authenticated users could access application status data.
* Session Storage: Researched storing user information locally in the browser to enhance user experience, especially for repeated actions like checking statuses.
* User-Friendly Status Display: Explored design best practices for displaying status information in a visually appealing and informative manner.

### Key Learning Outcomes
* Protected Routes and Authentication: Created a protected route /api/checkStatus that requires authentication to access application statuses.
* Session Storage: Utilized session storage to retain user email, simplifying repeated status checks.
* Frontend Display: Created a user-friendly interface to display application statuses (e.g., "Pending," "Under Process," "Completed") in a styled format.

### Implementation Insights
* Check Status Route: Developed a protected /api/checkStatus endpoint that queries the database for application statuses based on the authenticated user’s email.
* Session Storage Benefits: Implemented session storage to retain the user’s email between visits, reducing friction in the user experience.
* Status Visualization: Applied frontend techniques to create a visually organized display for application statuses, improving usability and clarity.

#  Automated Status Updates with Cron Jobs(Server Side configration)

Description
This feature automates the progression of adoption application statuses using a cron job, reducing manual workload for administrators and ensuring timely updates for applicants.

### Research Overview
Research focused on using Node.js with the node-cron library to automate application status transitions without manual intervention.

### Key Research Areas

* Automating Repetitive Tasks with Cron: Studied cron jobs and their use in automating backend processes at regular intervals.
* Time-Based Status Updates: Researched applying rules to update the status of applications based on time elapsed since submission.
* System Efficiency: Focused on reducing manual workload by implementing automated updates, contributing to operational efficiency.

### Key Learning Outcomes

* Server-Side Automation: Configured a cron job using Node.js and node-cron to automate application status updates at regular intervals.
* Workflow Optimization: Automated status changes to improve the application’s operational efficiency.
* Status Management: Defined rules to move applications from "Pending" to "Under Process" and finally to "Completed" based on specific time intervals.

### Implementation Insights
* Scheduled Status Updates: Configured a cron job to run every minute, updating adoption request statuses as needed.
Status Transition Rules:
* Applications move from "Pending" to "Under Process" if they remain pending for over 30 seconds.
* Applications move from "Under Process" to "Completed" if they remain in that status for over 1 minute.
Logging and Monitoring: Added logging to track the number of status updates performed by each cron job, making it easier to monitor and troubleshoot tasks.

