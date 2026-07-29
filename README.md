📝 PB Django Blogging Platform

A full-featured **Django-based blogging platform** where users can browse blogs, search by keywords, explore categories, and engage via comments. Admins and staff can manage posts, categories, and users through a secure dashboard.

⚙️ Tech Stack
Backend:
- 🐍 Python
- 🌐 Django 6.0.1
- 🔒 Django Authentication System
- 🛠️ Django ORM & Admin Panel

Database:
- 🗄️ SQLite (development)

Frontend / UI:
- 🎨 HTML, CSS, Bootstrap 4
- 🖼️ Django Templates

Forms & Enhancements:
- 📋 Django Forms
- ✨ django-crispy-forms + crispy-bootstrap4

Media Handling:
- 🖼️ Pillow (image uploads)

Dependencies:
- ⚡ asgiref
- 🧩 sqlparse
- 🌍 tzdata

🌟 Features
- 🏠 Home page with featured & recent posts
- 📂 Category-wise blog browsing
- 🔍 Keyword-based search
- 📖 Blog detail pages
- ℹ️ About section + social links

User Authentication
- 👤 Registration, Login, Logout
- 💬 Authenticated users can comment

Comment System
- ✅ Logged-in users can add comments
- 🚫 Empty comments rejected
- 📢 Success/Error messages displayed

Dashboard / Admin
- 📊 Dashboard access after login
- 📝 Add/Edit/Delete categories & posts
- 📰 Draft/Published status for posts
- 🌟 Mark featured posts
- 👥 Manage users & profiles

  Content Management
  - 🏷️ Blog title, slug, category, image
  - 📜 Short description & full body
  - 🔑 Unique slug generation
 
  📂 Project Structure
  - blogs → posts, categories, comments, search
  - dashboards → admin CRUD operations
  - assignments → about section & social links
  - pb_main → settings, URLs, main views
 
  🔐 Security Measures
  - 🔑 Django Authentication & Authorization
  - 🛡️ CSRF Protection enabled
  - 🔒 Password validators (length, similarity, common checks)
  - ✅ Form validation & input handling
  - 🧩 Unique slug generation
  - 🗑️ Delete actions restricted to POST
  - 🛡️ SecurityMiddleware, SessionMiddleware, CSRF, XFrameOptions
  - 🖼️ Safe image uploads via Pillow
 
  📌 Summary
  ✅ A complete blogging platform with:
  - Public blog browsing & search  
  - User authentication & comments  
  - Dashboard-based content management  
  - Image uploads  
  - Basic security features
 
  🚀 Getting Started
  # Navigate into project
   cd pb_main

# Install dependencies
   pip install -r requirements.txt

# Run migrations
   python manage.py migrate

# Start development server
   python manage.py runserver

🤝 Contributing
 Pull requests are welcome! For major changes, please open an issue first to discuss what you’d   like to change.

 Author
 Rajan Prajapati
 
