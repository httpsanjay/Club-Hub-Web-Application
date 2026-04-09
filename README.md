# Club Hub

A modern Django-based platform to **manage events, showcase projects, and connect teams** with a clean and minimal UI.

---

## Features

- 🔐 User Authentication (Signup / Login)
- 📅 Event Management (Create & View)
- 💻 Project Showcase
- 👥 Team Section
- 🎨 Premium UI with dynamic cards
- ⚡ Responsive and modern design

---

## 🛠 Tech Stack

- **Backend:** Django  
- **Database:** PostgreSQL  
- **Frontend:** HTML, CSS  
- **Auth:** Django Authentication  

---

## Screenshots

### 🏠 Home Page
<p align="center">
  <img src="Screenshots/SS1.png" width="30%" />
  <img src="Screenshots/SS2.png" width="30%" />
  <img src="Screenshots/SS3.png" width="30%" />
</p>

---

### Events & Projects
<p align="center">
  <img src="Screenshots/SS4.png" width="45%" />
  <img src="Screenshots/SS5.png" width="45%" />
</p>

---

### Create Pages
<p align="center">
  <img src="Screenshots/SS6.png" width="45%" />
  <img src="Screenshots/SS7.png" width="45%" />
</p>

---

### Authentication
<p align="center">
  <img src="Screenshots/SS8.png" width="45%" />
  <img src="Screenshots/SS9.png" width="45%" />
</p>

---

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/httpsanjay/Club-Hub-Web-Application.git
cd Club-Hub-Web-Application
```

---

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables

Create a `.env` file:

```
SECRET_KEY=your_secret_key
DB_NAME=Club_Hub
DB_USER=postgres
DB_PASSWORD=your_password
```

---

### 5. Run migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

---

### 6. Run server

```bash
python manage.py runserver
```

---

## 🚀 Future Improvements

- 🔍 Search & filter events  
- ❤️ Bookmark projects  
- 📊 Dashboard analytics  
- 🌐 Deployment support  

---

## 👨‍💻 Author

**Sri Sanjay**  
GitHub: https://github.com/httpsanjay
