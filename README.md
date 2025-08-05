📄 User CRUD API (Node.js + Express.js + MongoDB)
This project is a simple CRUD API for managing users using Node.js, Express.js, and MongoDB.

🚀 Features
Create, Read, Update, and Delete Users

RESTful API with JSON responses

MongoDB database connection using Mongoose

Centralized API folder structure for scalability

📂 Project Structure

project/
│
├── api/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── userController.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── userRoutes.js
│   └── app.js
│
├── server.js
├── .env
└── README.md
⚙️ Installation
1️⃣ Clone Repository

git clone https://github.com/yourusername/user-crud-node.git
cd user-crud-node
2️⃣ Install Dependencies

npm install
3️⃣ Setup Environment Variables
Create a .env file:


MONGO_URI=mongodb://localhost:27017/user_crud_db
PORT=5000
4️⃣ Run the Server

node server.js
Server will run at:


http://localhost:5000
🔑 API Endpoints
Method	Endpoint	Description	Request Body (JSON)
POST	/api/users	Create new user	{ "name": "John Doe", "email": "john@example.com", "age": 30 }
GET	/api/users	Get all users	None
GET	/api/users/:id	Get single user	None
PUT	/api/users/:id	Update user	{ "name": "John Smith", "email": "johnsmith@example.com", "age": 32 }
DELETE	/api/users/:id	Delete user	None

🛠 Example Requests (using cURL)
Create User

curl -X POST http://localhost:5000/api/users \
-H "Content-Type: application/json" \
-d '{"name":"John Doe","email":"john@example.com","age":30}'
Get All Users

curl -X GET http://localhost:5000/api/users
Get Single User

curl -X GET http://localhost:5000/api/users/64df45d2a12b34cd56ef7890
Update User

curl -X PUT http://localhost:5000/api/users/64df45d2a12b34cd56ef7890 \
-H "Content-Type: application/json" \
-d '{"name":"John Updated","email":"johnupdated@example.com","age":31}'
Delete User

curl -X DELETE http://localhost:5000/api/users/64df45d2a12b34cd56ef7890
🗄 Database
Default: MongoDB (Mongoose)

Update your connection in api/config/db.js if needed:


const mongoose = require('mongoose');

const connectDB = async () => {
    try {
        await mongoose.connect(process.env.MONGO_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true
        });
        console.log('MongoDB Connected...');
    } catch (err) {
        console.error(err.message);
        process.exit(1);
    }
};

module.exports = connectDB;
🔒 Validation & Error Handling
Unique email validation handled by Mongoose

Proper error responses with HTTP status codes:

400 for invalid input

404 if user not found

500 for server errors

🏗 Future Improvements
Add authentication (JWT)

Add pagination for user list

Add input validation using express-validator


