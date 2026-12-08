# InterLink

InterLink is a university project that helps students share project ideas and find people from different degree programs to work with. The interface is in Spanish and uses ITESO institutional email addresses.

## The idea

Students may need teammates with skills outside their own degree program. InterLink gives them one place to publish projects, discover opportunities and apply to join a team.

## Main features

- Account registration and login with an institutional email.
- Create projects with a description, required degree programs and team size.
- Search and filter projects by status and degree program.
- View project applications.
- Administration section.

## How it works

The frontend uses HTML, CSS and JavaScript. It communicates with a REST API using Axios. The backend uses Node.js, Express and MongoDB, with JWT for authentication and bcrypt for password hashing.

- [Frontend](Front_end/README.md)
- [Backend](Backend/README.md)
- [Postman collection](Backend/postman_collection.json)

## Run locally

Open the `Front_end` folder and launch `index.html` using Live Server in VS Code. The frontend is configured to use the deployed backend. Its current availability may vary.

To run the backend locally, install Node.js, configure the environment variables using `Backend/.env.template`, and run the following from the repository root:

```bash
cd Backend
npm install
npm run dev
```

If needed, update the frontend API URL to point to the local backend.

## Product perspective

The main idea is to make it easier for students to find collaborators, not just to list projects. Filters help students find relevant opportunities, and the application flow gives teams a way to manage interest.

If we continue developing the project, I would test how easily students can find a suitable project and measure how many applications lead to a successful team match. These are possible next steps, not measured results.

This is an academic project. See the repository history for individual contributions.
