The airline system you've described is a backend-managed application designed to handle core airline operations, specifically focusing on flights and in-flight items. It uses Spring Boot and JPA (Jakarta Persistence API) for object-relational mapping. The system includes entities such as:

Flight – Represents individual flights.

InflightItem – Represents items available for purchase or service on specific flights. Each item has a name, price, and is linked to a specific flight using a @ManyToOne relationship.

This structure enables:

Managing available in-flight products per flight.

Efficient mapping of flight-item relationships using annotations like @JsonBackReference and @JsonManagedReference to handle serialization properly.

Overall, the system lays a foundational backend model for airline operations with scalable, relational mappings.


🚀 How to Run the React App
Ensure Node.js (LTS) and npm are installed. You can download them from https://nodejs.org.

Clone the repository:

git clone https://github.com/your-username/your-repo-name.git
Navigate to the React project directory:

cd airline-frontend

Install dependencies:

npm install
Start the development server:

npm start
Open http://localhost:3000 in your browser to view the app.
