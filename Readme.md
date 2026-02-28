# Node.js Swagger API Project

This project is a Node.js-based API that uses Express.js and integrates Swagger for API documentation. It also includes a simple frontend to interact with the backend API.

---

## Installation

Follow these steps to set up and run the project locally:

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd Nodejs-swagger-api-master
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the server**:
   ```bash
   npm start
   ```

4. **Access the application**:
   - API Documentation: [http://localhost:2001/api-docs](http://localhost:2001/api-docs)
   - Frontend: [http://localhost:2001/index.html](http://localhost:2001/index.html)

---

## Code Explanation

### 1. **Project Structure**

```
Nodejs-swagger-api-master/
├── src/
│   ├── Data/
│   │   └── data.js          # Contains mock data for posts
│   ├── Routes/
│   │   └── posts.js         # Defines API routes for posts
│   ├── views/               # Contains EJS templates
│       ├── pages/
│           ├── index.ejs    # Main HTML template
│           └── index.css    # CSS for the frontend
├── public/
│   └── index.html           # Frontend to interact with the API
├── index.js                  # Main server file
├── package.json              # Project dependencies and scripts
└── Readme.md                 # Project documentation
```

---

### 2. **Main Server File: `index.js`**

The `index.js` file is the entry point of the application. It sets up the Express server and configures middleware.

#### Key Sections:
- **Importing Dependencies**:
  ```javascript
  import express from 'express';
  import cors from 'cors';
  import postRouter from './src/Routes/posts.js';
  ```
  - `express`: Web framework for building the server.
  - `cors`: Middleware to enable Cross-Origin Resource Sharing.
  - `postRouter`: Contains all the routes for handling posts.

- **Middleware Setup**:
  ```javascript
  app.use(cors());
  app.use(express.json());
  app.use('/posts', postRouter);
  ```
  - Enables CORS.
  - Parses incoming JSON requests.
  - Mounts the `postRouter` on the `/posts` path.

- **Starting the Server**:
  ```javascript
  app.listen(2001, () => {
    console.log('Server runs on port 2001');
  });
  ```
  - Starts the server on port `2001`.

---

### 3. **Routes: `src/Routes/posts.js`**

This file defines the API endpoints for managing posts. It uses the `express.Router` to group related routes.

#### Key Endpoints:

- **`GET /posts`**:
  Retrieves all posts from the `data` array.
  ```javascript
  postRouter.get('/', (req, res) => {
    res.json(data);
  });
  ```

- **`GET /posts/:id`**:
  Retrieves a specific post by its ID.
  ```javascript
  postRouter.get('/:id', (req, res) => {
    const post = data.find((post) => post.id === +req.params.id);
    if (!post) {
      return res.status(404).json({ error: 'Post not found' });
    }
    res.json(post);
  });
  ```

- **`POST /posts`**:
  Creates a new post and adds it to the `data` array.
  ```javascript
  postRouter.post('/', (req, res) => {
    try {
      const post = {
        ...req.body,
        id: data.length + 1,
      };
      data.push(post);
      res.json(post);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  });
  ```

- **`DELETE /posts/:id`**:
  Deletes a post by its ID from the `data` array.
  ```javascript
  postRouter.delete('/:id', (req, res) => {
    const post = data.find((post) => post.id === +req.params.id);
    if (!post) {
      return res.status(404).json({ error: 'Post not found' });
    }
    data.splice(data.indexOf(post), 1);
    res.status(200).json({ message: 'Post deleted successfully' });
  });
  ```

---

### 4. **Frontend: `public/index.html`**

The frontend is a simple HTML page that interacts with the API using JavaScript's `fetch` API.

#### Key Features:
- **Get All Posts**:
  ```javascript
  document.getElementById('getAllPosts').addEventListener('click', async () => {
    const response = await fetch('http://localhost:2001/posts');
    const data = await response.json();
    displayOutput(data);
  });
  ```

- **Get Post by ID**:
  ```javascript
  document.getElementById('getPostByIdForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const postId = document.getElementById('postId').value;
    const response = await fetch(`http://localhost:2001/posts/${postId}`);
    const data = await response.json();
    displayOutput(data);
  });
  ```

- **Create New Post**:
  ```javascript
  document.getElementById('createPostForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const userId = document.getElementById('userId').value;
    const title = document.getElementById('title').value;
    const body = document.getElementById('body').value;
    const response = await fetch('http://localhost:2001/posts', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ userId, title, body }),
    });
    const data = await response.json();
    displayOutput(data);
  });
  ```

- **Delete Post by ID**:
  ```javascript
  document.getElementById('deletePostForm').addEventListener('submit', async (e) => {
    e.preventDefault();
    const postId = document.getElementById('deletePostId').value;
    const response = await fetch(`http://localhost:2001/posts/${postId}`, {
      method: 'DELETE',
    });
    const data = await response.json();
    displayOutput(data);
  });
  ```

---

This README now serves as a guide to understanding the code and its functionality. Let me know if you need further refinements!
