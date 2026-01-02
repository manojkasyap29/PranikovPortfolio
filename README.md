🌐🔐 Pranikov Corporate Portfolio  
A Full-Stack Corporate Portfolio Website with Admin Dashboard

👁️‍🗨️ Overview  
Pranikov Corporate Portfolio is a modern, professional full-stack portfolio platform that:

- Showcases corporate identity, projects, services, and journey  
- Uses a Spring Boot backend and React 19 frontend  
- Stores images securely using Cloudinary CDN  
- Manages metadata and submissions with PostgreSQL  
- Provides an admin dashboard for content and media management  

🚀 Features  
- Multi-page corporate portfolio (Home, About, Journey, Projects, Services, Contact)  
- Admin dashboard for managing content and images  
- Cloudinary-based image upload and delivery  
- Contact form submission and storage  
- Admin API key–based authentication  
- Responsive UI with Tailwind CSS  
- Image slideshow and particle background effects  
- Scroll-based animations using custom hooks  
- Performance optimized with CDN, lazy loading, and code splitting  

📂 Project Structure  

Pranikov-Corporate-Portfolio/  
├── backend/                     # Spring Boot backend (Java 17)  
│   ├── src/main/java             # REST APIs, filters, services  
│   ├── src/main/resources        # application.yml, configs  
│   ├── pom.xml                   # Maven dependencies  
│   └── docker-compose.yml        # Docker & PostgreSQL setup  
│  
├── frontend/                    # React 19 + TypeScript + Vite  
│   ├── src/                     # Pages, components, hooks  
│   ├── public/                  # Static assets  
│   ├── package.json             # Frontend dependencies  
│   └── vite.config.ts            # Vite configuration  
│  
├── cloudinary/                  # Cloudinary setup docs & scripts  
│  
├── data/                        # JSON data (contacts, image metadata)  
│  
└── README.md                    # Project documentation  

🔁 Application Workflow  

1. User accesses the React frontend in the browser.  
2. Frontend fetches content via REST APIs from Spring Boot backend.  
3. Backend authenticates admin requests using API key filter.  
4. Images are uploaded to and served from Cloudinary CDN.  
5. PostgreSQL stores contact submissions and image metadata.  
6. Admin dashboard allows managing content and media.  

🛠️ Tech Stack  

Layer | Technology  
----- | ----------  
Frontend | React 19, TypeScript, Vite, Tailwind CSS  
UI & Effects | Lucide React, Particle Background, Animations  
Backend | Java 17, Spring Boot 3.4.1  
Database | PostgreSQL + JPA/Hibernate  
Media Storage | Cloudinary CDN  
Authentication | Admin API Key  
API Style | RESTful APIs  
Build Tools | Maven, npm  
Deployment | Docker, Render  

🚀 Usage  

1. Clone the repository.  
2. Configure environment variables for database and Cloudinary.  
3. Run the Spring Boot backend server.  
4. Start the React frontend using Vite.  
5. Access the portfolio website in the browser.  
6. Use the Admin Portal to manage content and images.  

🔐 Environment Variables  

Database:  
- DB_URL  
- DB_USERNAME  
- DB_PASSWORD  

Cloudinary:  
- CLOUDINARY_CLOUD_NAME  
- CLOUDINARY_API_KEY  
- CLOUDINARY_API_SECRET  
- CLOUDINARY_FOLDER  

Admin & CORS:  
- ADMIN_API_KEY  
- CORS_ALLOWED_ORIGINS or CORS_ALLOWED_ORIGIN_PATTERNS  
