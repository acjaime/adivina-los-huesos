# Adivina los Huesos

## Game Overview
Adivina los Huesos is an engaging quiz game that helps players learn about human bones. Players are presented with various questions regarding the names and functions of bones in the human skeleton. The game aims to educate and entertain, making learning about anatomy enjoyable.

## Technologies
- **Frontend:** React, JavaScript, HTML, CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB for storing questions and high scores
- **Hosting:** Heroku for backend and Netlify for frontend

## Installation Instructions
To run the project locally, follow these steps:

1. **Clone the Repository**  
   Open your terminal and run:  
   ```bash  
   git clone https://github.com/acjaime/adivina-los-huesos.git  
   ```  

2. **Navigate to the Project Directory**  
   ```bash  
   cd adivina-los-huesos  
   ```  

3. **Install Dependencies**  
   For the frontend, run:  
   ```bash  
   cd frontend  
   npm install  
   ```  
   For the backend, run:  
   ```bash  
   cd backend  
   npm install  
   ```  

4. **Run the Application**  
   - For the frontend:  
   ```bash  
   npm start  
   ```  
   - For the backend:  
   ```bash  
   npm start  
   ```  

5. **Environment Variables**  
   Set up a `.env` file in the backend directory with the following configurations:
   ```plaintext
   DATABASE_URL=<your_mongodb_connection_string>
   PORT=5000
   ```

## API Configuration
The backend API follows RESTful principles and exposes the following endpoints:
- **GET /api/questions**  
  Returns a list of available quiz questions.
- **POST /api/scores**  
  Submits the player's score after finishing a game.  
  - **Body:** {"playerName": "string", "score": number}
- **GET /api/scores**  
  Retrieves the high scores of players.

### Example API Call
To fetch questions, make a GET request to `/api/questions`. You can use tools like Postman or Axios for these requests.  

**Note:** Ensure your MongoDB instance is running and properly connected.

## Contribution
Feel free to contribute to this project by forking the repository and submitting pull requests.  
Join our community and help make the game even better!