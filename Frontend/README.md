# Employee Management System: Frontend

The React frontend of the Employee Management System. It lets users manage employee records, search employees by department, and upload profile images.

## Features

- View all employees as paginated cards
- Add new employees
- Upload a profile image and preview it before submitting
- Update employee details
- Delete employees with confirmation
- Search employees by department
- Responsive interface using React Bootstrap

## Tech Stack

- React.js
- React Bootstrap and Bootstrap
- React Router DOM
- Axios
- CSS

## Project Structure

```
frontend/
├── public/
├── src/
│   ├── assets/
│   │   └── css/
│   │       ├── Header.css
│   │       ├── EmployeeCard.css
│   │       ├── Home.css
│   │       └── InsertEmployee.css
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── EmployeeCard.jsx
│   │   └── Pagination.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── InsertEmployee.jsx
│   ├── services/
│   │   └── employeeService.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── ...
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (includes npm)
- The backend server running at `http://localhost:3000`

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mihir-baldaniya/employee-CRUD
   cd employee-CRUD/frontend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Start the development server:

   ```bash
   npm run dev
   ```

4. Open the URL shown in the terminal, usually `http://localhost:5173`.

## Backend Connection

The API service uses `http://localhost:3000` as the base URL. Update it if your backend runs elsewhere.

| Method | Endpoint       | Purpose                                     |
| ------ | -------------- | ------------------------------------------- |
| GET    | `/get`         | Get all employees                           |
| POST   | `/insertimage` | Add an employee with an optional image      |
| PATCH  | `/:id`         | Update employee details                     |
| DELETE | `/:id`         | Delete an employee                          |
| GET    | `/search/:key` | Search by department (case-insensitive)     |

### Adding an Employee

Send `POST /insertimage` as `multipart/form-data`:

| Field            | Type   | Required |
| ---------------- | ------ | -------- |
| `EmployeeName`   | Text   |          |
| `EmployeeSalary` | Number |          |
| `Department`     | Text   |          |
| `profile`        | File   | No       |

The image field must be named `profile` to match the backend's Multer configuration.

### Profile Images

Uploaded images are served from:

```
http://localhost:3000/uploads/IMAGE_FILENAME
```

## Deployment

Configure the API base URL and the image URL to point to your deployed backend.

## Author

**Mihir Baldaniya**

GitHub: [mihir-baldaniya/employee-CRUD](https://github.com/mihir-baldaniya/employee-CRUD)
