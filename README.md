# My MERN Project

This is a full-stack MERN (MongoDB, Express, React, Node.js) application deployed on AWS EC2.  
This repository documents every step of the project setup with **detailed explanations** and **snapshots**.

---

## Project Structure

StegHub-MERN-Project/

│── client/ # React frontend

│── server/ # Node.js + Express backend

│── images/ # Setup and deployment snapshots

│── AWS-Setup.md # EC2 + AWS configuration guide

│── Backend-Setup.md # Backend setup documentation

│── Frontend-Setup.md # Frontend setup documentation

│── Postman-Testing.md # API testing with Postman

│── Deployment.md # Final deployment steps

│── README.md # Main documentation


---

## Features
- Backend API with **Express.js**
- Database integration with **MongoDB**
- Frontend built in **React.js**
- Deployed on **AWS EC2 (Ubuntu)**
- API testing with **Postman**
- Fully documented with screenshots

---

## Prerequisites
Before you begin, make sure you have:
- AWS Account
- Git & Git Bash
- Node.js and NPM
- MongoDB Atlas (or local MongoDB)

---

## Project Snapshots
All screenshots are saved inside the `/images` folder.  
Each step in the guides (`AWS-Setup.md`, `Backend-Setup.md`, etc.) references these snapshots.


## AWS Setup for MERN-Project

This guide explains how to set up the AWS environment for the MERN project, starting from launching an EC2 instance to preparing it for backend deployment.


### Launching an EC2 Instance

- Log in to your AWS Management Console and navigate to EC2.

- Click Launch Instance.

- Choose Ubuntu Server 20.04 LTS as the AMI, or select another version depending on your preference.

- Choose the t2.micro instance type (eligible for free tier) and click Next: Configure Instance Details.

- Keep default settings unless needed, then click Next: Add Storage.

- Add storage if required, then click Next: Add Tags. You can tag your instance for easier identification. Example:
Key: Name, Value: MERN-Project

Click Next: Configure Security Group. Add inbound rules to allow

SSH (Port 22) – to connect to the server

HTTP (Port 80) – for web traffic

- Review and click Launch. Select an existing key pair or create a new one to access your instance via SSH.

Once launched, locate your Public IP and Public DNS in the instance details.

![aws running instance](images/01-aws-running-instance.png)  


## Connecting to Your Instance

- Open SSH client on your local machine.

- Navigate to the folder containing your key pair .pem file.

- Connect to your EC2 instance

```
ssh -i "your-key.pem" ubuntu@<Public-IP-or-DNS>
```
### Backend configuration

Once connected, update your Ubuntu packages
```
sudo apt update
```
![ubuntu update](images/02-ubuntu-update.png)

Upgrade installed packages
```
sudo apt upgrade -y
```
![ubuntu upgrade](images/03-ubuntu-upgrade.png)


## Installing Node.js and NPM

Add Node.js repository
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
```
Install Node.js and NPM
```
sudo apt-get install -y nodejs
```
Verify installation
```
node -v
npm -v
```
![installing pre-requisites](images/04-installing-pre-requisites.png)

## Setting Up Project Directory

Create project folder
```
mkdir Todo
cd Todo
```
Initialize npm project
```
npm init -y
```
![application code setup](images/05-application-code-setup.png)

Install Express and dotenv
```
npm install express dotenv
```
## Creating Backend Files

Create index.js
```
touch index.js
```
Open index.js in Vim and paste server code
```
vim index.js
```
```
javascript

const express = require('express');
require('dotenv').config();
const app = express();
const port = process.env.PORT || 5000;

app.use((req, res, next) => {
    res.header("Access-Control-Allow-Origin", "*");
    res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
    next();
});

app.get('/', (req, res) => res.send('Welcome to Express'));

app.listen(port, () => console.log(`Server running on port ${port}`));
```
![index js file](images/06-index-js-file.png) 

### Start your Express server

After creating index.js and adding your code, run
```
node index.js
```
You should see
Server running on port 5000
![server running on port 5000](images/07-server-running-on-port-5000.png)

### You need to create an inbound rule in EC2 security group to allow on port 5000 

1. Go to your EC2 instance in the AWS Console.
2. Navigate to *Security groups*.
3. Under *Inbound rules, click **Edit inbound rules*.
4. Add a new rule:
   - *Type:* Custom TCP
   - *Port Range:* 5000
   - *Source:* 0.0.0.0/0 (or restrict to your IP for security)
5. Save the rule.

Verify the server in browser
http://<PublicIP-or-PublicDNS>:5000
You should see "Welcome to Express"
![express webserver running](images/08-express-webserver-running.png)

Change to Todo folder 
```
cd ..
```
Install Mongoose
```
npm install mongoose
```

Move into models folder and create todo.js
```
mkdir models
cd models
touch todo.js
```
Open todo.js in Vim and add schema & model
```
Vim todo.js
```
```
const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const TodoSchema = new Schema({
  action: { type: String, required: [true, 'The todo text field is required'] }
});

const Todo = mongoose.model('todo', TodoSchema);
module.exports = Todo;
```
save and exit with :wq
![todo js file](images/09-todo-js-file.png)

Navigate to route directory open api.js in Vim
```
Vim api.js
```
Delete previous code with :%d and paste new code:
```
const express = require('express');
const router = express.Router();

// Import Todo model
const Todo = require('../models/todo');

// GET all todos
router.get('/todos', (req, res, next) => {
  Todo.find({}, 'action')
    .then(data => res.json(data))
    .catch(next);
});

router.post('/todos', (req, res, next) => {
  if (req.body.action && req.body.action.length > 0) {
    Todo.create(req.body)
      .then(data => res.json(data))
      .catch(next);
  } else {
    res.json({ error: "The input field is empty" });
  }
});

router.delete('/todos/:id', (req, res, next) => {
  Todo.findOneAndDelete({ _id: req.params.id })
    .then(data => res.json(data))
    .catch(next);
});

module.exports = router;
```
save and exit Vim :wq
![vim js file](images/10-vim-js-file.png)

## MongoDB Database Setup

Sign up for MongoDB Atlas / mLab (Cloud MongoDB Service)

Go to MongoDB Atlas
 and create a free account.

Create a Cluster (Free Tier).
![mongodb setup](images/11-mongodb-setup.png)

Choose AWS as your cloud provider and pick a region close to you.
![mongodb database setup](images/12-mongodb-database-setup.png)

Create a database and collection

Inside your cluster, click Database > Create Database.

Name the database, e.g., TodoDB.

Name your collection, e.g., Todos.

Get your connection string

In the cluster dashboard, click Connect > Connect Your Application.

Copy the connection string URI. It will look like:
`mongodb+srv://<username>:<password>@<cluster-address>/<dbname>?retryWrites=true&w=majority`
Create a .env file in your project root
```
cd ~/Todo  
touch .env
```
Open .env and add your connection string you copied in MongoDB 
Do NOT paste as you copied. You need to replace placeholders:
```
<username> -> your MongoDB username

<password> -> your MongoDB password

<dbname> -> your database name, e.g., TodoDB
```
![connection string](images/13-connection-string.png)

Now you have to update your index.js so your backend uses the .env MongoDB connection string properly.
```
cd ~/Todo
vim index.js
```
Delete the old content (in Vim: press Esc -> :%d -> Enter)

Enter insert mode
Press i in Vim to start editing.

Paste the following code

```
// Import required modules
const express = require('express');
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const routes = require('./routes/api'); // Routes for To-Do API
require('dotenv').config(); // Load .env variables

const app = express();
const port = process.env.PORT || 5000;

// Connect to MongoDB
mongoose.connect(process.env.DB, {
  useNewUrlParser: true,
  useUnifiedTopology: true
})
.then(() => console.log('Database connected successfully'))
.catch(err => console.log('Database connection error:', err));

// Use node's promise for mongoose
mongoose.Promise = global.Promise;

// Middleware for headers
app.use((req, res, next) => {
  res.header("Access-Control-Allow-Origin", "*");
  res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
  next();
});

// Middleware for parsing JSON
app.use(bodyParser.json());

// Routes
app.use('/api', routes);

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err);
  next();
});

// Start server
app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
```

Start sever
```
node index.js
```
You should see:
Database connected successfully
Server running on port 5000

Open browser to test your server URL
`http://<Public-IP-or-DNS>:5000`

## Postman Installation & Setup

-Download and Install Postman

-Go to Postman website

-Download for your OS (Windows, macOS, or Linux).

-Install and open it.

-Create a new workspace

-Click Workspaces → Create Workspace

-Name it MERN API Testing

### Testing API Endpoint

Testing GET (fetch todos)
-Open Postman and create a new request
-Set method to GET
-Enter your endpoint URL
`http://<Public-IP-or-DNS>:5000/api/todos`
-Click Send.

If your database is empty, you’ll get an empty array [].
![postman get tests](images/15-postman-get-tests.png)

Testing POST (create todo)
-Create another request
-Set method to POST
-Enter the URL
`http://<Public-IP-or-DNS>:5000/api/todos`

Go to Body -> raw -> JSON and paste:
```
{
  "action": "Fix the bug"
}
```
-Click send
-Response should return the created todo project
![post request](images/16-post-request.png)

Testing GET again to verify new data
-send a GET request to 
`http://<Public-IP-or-DNS>:5000/api/todos`
-Now you should see:
```
  {
    "_id": 1,
    "action": "Fix the bug",
  }
```
![get request](images/17-get-request.png)

## React Frontend Creation
```
npx create-react-app client
cd client
```
Install concurrently and nodemon (in project root)
```
npm install concurrently --save-dev
```
```
npm install nodemon --save-dev
```
This installs them as devDependencies in the root project. nodemon will be used to run your server in watch mode, and concurrently will run both client and server with one command.
![react app creation](images/18-react-app-creation.png)

### In Todo folder replace/add scripts to packages.json
![default package.json file](images/19-default-package-json-file.png)
```
"scripts": {
    "start": "node index.js",
    "start-watch": "nodemon index.js",
    "dev": "concurrently \"npm run start-watch\" \"cd client && npm start\"",
  },
  ```
![replaced package.json](images/20-replaced-package-json.png)


Add "proxy" to client/package.json (so fetch calls to /api forward to the backend)

Open client/package.json and add a top-level "proxy" entry
```
cd client
```
Open the package.json file
```
vi package.json
```
![default key value in package.json](images/21-default-key-value-in-package-json.png)
Add the key value pair to it
```
 "proxy": "http://localhost:5000"
 ```
![added key value in package.json](images/22-added-key-value-in-package-json.png)

In your Todo directory run
```
npm run dev
```
You should see two things happening in the terminal

nodemon starting the node server.js on `Server running on port 5000`.

React dev server starting on `http://localhost:3000`.
![npm run dev success](images/23-npm-run-dev-success.png)

To be able to access the application from internet you have to add new security Group rule on EC2, open inbound rule to add TCP port 3000 ON EC2
![inbound rules open port3000](images/24-inbound-rules-open-port3000.png)

Access on internet
![react webpage](images/25-react-webpage.png)

Create your React Components
```
cd clients
```
Move to the src directory
```
cd src
```
Create a component  folder inside your src folder
```
mkdir components
```
Inside components directory create three files Input.js ListTodo.js Todo.js
```
touch Input.js ListTodo.js Todo.js
```
![creating react components](images/26-creating-react-components.png)

Open Input.js file
```
vi Input.js
```
Paste: 
```
import React, { Component } from 'react';
import axios from 'axios';

class Input extends Component {
  state = {
    action: ""
  };

  addTodo = () => {
    const task = { action: this.state.action };

    if (task.action && task.action.length > 0) {
      axios.post('/api/todos', task)
        .then(res => {
          if (res.data) {
            this.props.getTodos();
            this.setState({ action: "" });
          }
        })
        .catch(err => console.log(err));
    } else {
      console.log('input field required');
    }
  };

  handleChange = (e) => {
    this.setState({
      action: e.target.value
    });
  };

  render() {
    let { action } = this.state;
    return (
      <div>
        <input 
          type="text" 
          onChange={this.handleChange} 
          value={action} 
        />
        <button onClick={this.addTodo}>Add Todo</button>
      </div>
    );
  }
}

export default Input;
```
![input js file](images/27-input-js-file.png)

Move to the src folder
```
cd ..
```
move to client folder
```
cd ..
```
Install Axios
```
npm install axios
```
Go to components directory
```
cd src/components
```
Open ListTodo.js
```
vi ListTodo.js
```
Paste
```
import React from 'react';

const ListTodo = ({ todos, deleteTodo }) => {
  return (
    <ul>
      {todos && todos.length > 0 ? (
        todos.map((todo) => (
          <li key={todo._id} onClick={() => deleteTodo(todo._id)}>
            {todo.action}
          </li>
        ))
      ) : (
        <li>No todo(s) left</li>
      )}
    </ul>
  );
};

export default ListTodo;
```
![list todo js file](images/29-list-todo-js-file.png)

Next go to Todo.js
```
vi Todo.js
```
Paste
```
import React, { Component } from 'react';
import axios from 'axios';
import Input from './Input';
import ListTodo from './ListTodo';

class Todo extends Component {
  state = {
    todos: []
  };

  componentDidMount() {
    this.getTodos();
  }

  getTodos = () => {
    axios.get('/api/todos')
      .then(res => {
        if (res.data) {
          this.setState({
            todos: res.data
          });
        }
      })
      .catch(err => console.log(err));
  };

  deleteTodo = (id) => {
    axios.delete(`/api/todos/${id}`)
      .then(res => {
        if (res.data) {
          this.getTodos();
        }
      })
      .catch(err => console.log(err));
  };

  render() {
    let { todos } = this.state;
    return (
      <div>
        <h1>My Todo(s)</h1>
        <Input getTodos={this.getTodos} />
        <ListTodo todos={todos} deleteTodo={this.deleteTodo} />
      </div>
    );
  }
}

export default Todo;
```
![todo js file](images/30-todo-js-file.png)

Next make adjustment to your React code. Delete the logo and adjust our App.js

move to the src folder
```
cd ..
```
Run
```
vi App.js
```
Paste:
```
import React from 'react';
import Todo from './components/Todo';
import './App.css';

const App = () => {
  return (
    <div className="App">
      <Todo />
    </div>
  );
};

export default App;
```
Exit :wq
![react code adjustment](images/31-react-code-adjustment.png)

In the src directory open App.css
```
App.css
```
Paste:
```
.App {
  text-align: center;
  font-size: calc(10px + 2vmin);
  width: 60%;
  margin-left: auto;
  margin-right: auto;
}

input {
  height: 40px;
  width: 50%;
  border: none;
  border-bottom: 2px #101113 solid;
  background: none;
  font-size: 1.5rem;
  color: #787a80;
}

input:focus {
  outline: none;
}

button {
  width: 25%;
  height: 45px;
  border: none;
  margin-left: 10px;
  font-size: 25px;
  background: #101113;
  border-radius: 5px;
  color: #787a80;
  cursor: pointer;
}

button:focus {
  outline: none;
}

ul {
  list-style: none;
  text-align: left;
  padding: 15px;
  background: #171a1f;
  border-radius: 5px;
}

li {
  padding: 15px;
  font-size: 1.5rem;
  margin-bottom: 15px;
  background: #282c34;
  border-radius: 5px;
  overflow-wrap: break-word;
  cursor: pointer;
}

@media only screen and (min-width: 300px) {
  .App {
    width: 80%;
  }

  input {
    width: 100%;
  }

  button {
    width: 100%;
    margin-top: 15px;
    margin-left: 0;
  }
}

@media only screen and (min-width: 640px) {
  .App {
    width: 60%;
  }

  input {
    width: 50%;
  }

  button {
    width: 30%;
    margin-left: 10px;
    margin-top: 0;
  }
}
```
Save and exit :wq
![app css file](images/32-app-css-file.png)

In the src directory open the index.css
```
vim index.css
```
Paste: 
```
body {
  margin: 0;
  padding: 0;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",
    "Roboto", "Oxygen", "Ubuntu", "Cantarell", "Fira Sans",
    "Droid Sans", "Helvetica Neue", sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  box-sizing: border-box;
  background-color: #282c34;
  color: #787a80;
}

code {
  font-family: source-code-pro, Menlo, Monaco, Consolas,
    "Courier New", monospace;
}
```
![index css file](images/33-index-css-file.png)

Go to the Todo directory
```
cd ../..
```
```
npm run dev
```
![successful todo app](images/34-successful-todo-app.png)

Test on the internet
![todo webserver](images/35-todo-webserver.png)
![todo testing](images/36-todo-listing.png)


## Side Self Study

Alongside building this project, I did some light research to strengthen my understanding of core web development concepts:

### Database Management Systems (DBMS)

Relational DBMS (e.g., MySQL, PostgreSQL) use structured tables and are best for applications with strict schemas and relationships between data.

NoSQL databases (e.g., MongoDB) store data more flexibly, often as JSON documents. They are better suited for projects like this Todo app, where scalability and flexibility are important.

### Web Application Frameworks

On the backend (server-side), frameworks like Express.js help simplify routing, middleware, and API creation.

On the frontend (client-side), frameworks like React make it easier to build reusable components and manage UI state.

### JavaScript Practice

I revisited basic syntax such as variables, loops, and functions, which helped me better understand the logic in both frontend and backend code.

### RESTful API

I learned that a REST API defines rules for structuring endpoints (GET, POST, PUT, DELETE) so the frontend and backend can communicate clearly.

This project used REST principles to allow React to fetch, add, update, and delete todos from the Express server.

### CSS Basics

I explored how CSS is used to style web pages.

While this project focused on functionality first, I got familiar with selectors, properties, and values to customize the look of React components later on.

## Conclusion

This project gave me hands-on experience with the MERN stack and showed me how the different parts of a web application connect together.

From launching an AWS EC2 instance, setting up the Node/Express backend, connecting it with MongoDB, and then building a React frontend, I was able to see the full flow, from writing code to actually running a working application.

I also practiced testing APIs with Postman, used Axios to link the frontend and backend, and learned how important it is to document each step so that others can follow along.

Overall, this project was a solid introduction to full-stack development and cloud deployment, and it gave me confidence to continue improving with more advanced features in the future.