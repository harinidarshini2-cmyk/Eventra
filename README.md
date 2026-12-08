# 🎟️ Eventra – Online Event Registration System

**A Web-Based Platform for Seamless Event Registration and Management**

Eventra is a Python-based web application designed to simplify the process of online event registration and management. It provides a centralized platform where users can explore event information, register for events and manage registration details efficiently.

The project aims to make event registration more accessible, organized and user-friendly through a structured web application.

---

## 📌 1. Problem Statement

Traditional event registration processes can involve manual data collection, scattered registration records and time-consuming management.

Eventra aims to address these challenges by providing a centralized digital platform that simplifies event registration, organizes participant information and improves the overall registration experience.

## 🎯 2. Project Objectives

- Develop a simple and user-friendly online event registration platform.
- Simplify the event registration process.
- Organize and maintain participant information.
- Reduce manual registration efforts.
- Provide a structured system for event information management.
- Build a scalable foundation for future enhancements.

## ✨ 3. Key Features

- **Online Event Registration:** Enables users to register for events through a web interface.
- **User Management:** Supports organized handling of user information.
- **Event Management:** Provides a structured approach to event information.
- **Database Integration:** Stores application and registration information using SQLite.
- **Web-Based Interface:** Offers an accessible interface using HTML and CSS.
- **Backend Processing:** Handles application logic through Python and Flask.
- **API Integration:** REST API support for structured communication between application components.
- **Containerization:** Docker support for consistent application deployment.

*Note: Retain the API and Docker features here only if they are implemented in your project.*

## 🛠️ 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Web application framework |
| HTML5 | Frontend structure |
| CSS3 | Interface styling |
| SQLite | Database management |
| REST API | Application communication |
| Docker | Containerization and deployment |

## 🏗️ 5. System Architecture

Eventra follows a layered web application architecture.

1. **Presentation Layer:** HTML and CSS provide the user interface.
2. **Application Layer:** Python and Flask handle application logic and user requests.
3. **API Layer:** REST API endpoints facilitate structured data communication.
4. **Database Layer:** SQLite manages application data and registration records.
5. **Deployment Layer:** Docker provides an environment for packaging and running the application.

## 📂 6. Project Structure

```text
Eventra/
│
├── .github/
│   └── workflows/
│
├── static/
│   └── css/
│
├── templates/
│
├── tests/
│
├── test/
│   └── tests/
│
├── app.py
├── database.py
├── cache.py
├── seed.py
├── Dockerfile
├── .dockerignore
├── requirements.txt
└── README.md
```

## ⚙️ 7. Installation and Setup

Follow these steps to run Eventra locally.

**Step 1: Clone the repository**

```bash
git clone https://github.com/harinidarshini2-cmyk/Eventra.git
```

**Step 2: Navigate to the project directory**

```bash
cd Eventra
```

**Step 3: Create a virtual environment**

```bash
python -m venv venv
```

**Step 4: Activate the virtual environment**

Windows:

```bash
venv\Scripts\activate
```

**Step 5: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 6: Run the application**

```bash
python app.py
```

**Step 7: Open in your browser**

```text
http://127.0.0.1:5000/
```

*These instructions assume the application uses the default Flask development port and supports running through app.py.*

## 🐳 8. Docker Deployment

Docker can be used to package the Eventra application and its dependencies into a container.

Build the Docker image:

```bash
docker build -t eventra .
```

Run the container:

```bash
docker run -p 5000:5000 eventra
```

*Docker instructions apply when the Dockerfile is configured for this execution method.*

## 🔮 9. Future Enhancements

- Email confirmation after successful registration.
- QR-code-based event tickets.
- Online payment integration.
- Event search and filtering.
- Automated registration confirmation.
- Event analytics and reporting dashboard.
- Cloud deployment and improved scalability.
- Advanced authentication and security features.

## 🎓 10. Learning Outcomes

Through Eventra, the project focuses on developing practical knowledge of:

- Python-based backend development.
- Flask web application development.
- Frontend and backend integration.
- Relational database management.
- REST API development.
- Application testing and debugging.
- Docker-based application deployment.

## 👩‍💻 11. Developer

**Harini Darshini**

B.Tech
