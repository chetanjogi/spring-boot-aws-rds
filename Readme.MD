# Spring Boot AWS RDS - Job Portal REST API

A Spring Boot REST API connected to AWS RDS (PostgreSQL) and deployed on AWS Elastic Beanstalk. This project demonstrates full-stack cloud deployment with a real managed database.

## 🚀 Live Demo
Deployed on AWS Elastic Beanstalk  
**Base URL:** `http://<your-beanstalk-domain>.elasticbeanstalk.com`

---

## 📌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/load` | Load initial sample job data into DB |
| GET | `/jobPosts` | Get all job posts |
| GET | `/jobPost/{postId}` | Get a specific job post by ID |
| POST | `/jobPost` | Add a new job post |
| PUT | `/jobPost` | Update an existing job post |
| DELETE | `/jobPost/{postId}` | Delete a job post by ID |
| GET | `/jobPosts/keyword/{keyword}` | Search jobs by keyword |

### Example Response - `GET /jobPosts`
```json
[
  {
    "postId": 1,
    "postProfile": "Java Developer",
    "postDesc": "Must have good experience in core Java and advanced Java",
    "reqExperience": 2,
    "postTechStack": ["Core Java", "J2EE", "Spring Boot", "Hibernate"]
  },
  {
    "postId": 2,
    "postProfile": "Frontend Developer",
    "postDesc": "Experience in building responsive web applications using React",
    "reqExperience": 3,
    "postTechStack": ["HTML", "CSS", "JavaScript", "React"]
  }
]
```

---

## 🛠️ Tech Stack

- **Java 21** - Programming language
- **Spring Boot 4.x** - Web framework
- **Spring Data JPA** - Database ORM
- **Hibernate** - JPA implementation
- **Lombok** - Reduces boilerplate code
- **PostgreSQL** - Relational database
- **Maven** - Build tool
- **AWS RDS** - Managed PostgreSQL cloud database
- **AWS Elastic Beanstalk** - Cloud deployment platform
- **pgAdmin 4** - Database management GUI

---

## 📁 Project Structure

```
spring-boot-aws/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/chetanjogi/springbootaws/
│       │       ├── SpringBootAwsApplication.java
│       │       ├── controller/
│       │       │   └── JobController.java       ← REST endpoints
│       │       ├── model/
│       │       │   └── JobPost.java             ← Entity/DB table
│       │       ├── repo/
│       │       │   └── JobRepo.java             ← JPA Repository
│       │       └── service/
│       │           └── JobService.java          ← Business logic
│       └── resources/
│           └── application.properties           ← DB config & server port
├── target/
│   └── springboot-aws-rds.jar                   ← Built JAR (not in GitHub)
├── pom.xml
└── README.md
```

---

## ☁️ Architecture

```
[Postman / Browser]
        ↓
[AWS Elastic Beanstalk]  ←  hosts the Spring Boot JAR
        ↓
[AWS RDS - PostgreSQL]   ←  managed cloud database
        ↓
[Spring_Aws Database]    ←  job_post table
```

---

## ⚙️ How to Run Locally

### Prerequisites
- Java 21+
- Maven 3.x
- PostgreSQL installed locally (or use your AWS RDS endpoint)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/chetanjogi/spring-boot-aws.git
cd spring-boot-aws

# 2. Set your database credentials in application.properties
# spring.datasource.url=jdbc:postgresql://<your-db-host>:5432/<your-db-name>
# spring.datasource.username=<your-username>
# spring.datasource.password=<your-password>

# 3. Build the JAR
mvn clean package

# 4. Run the app
java -jar target/springboot-aws-rds.jar

# 5. Load initial data first!
# GET http://localhost:5000/load

# 6. Test endpoints
# GET http://localhost:5000/jobPosts
```

---

## 🗄️ Database Setup (AWS RDS)

### RDS Configuration
- **DB Engine:** PostgreSQL
- **DB Identifier:** `my-springbootaws-db`
- **Instance class:** `db.t3.micro`
- **Region:** `us-east-1`
- **Database name:** `Spring_Aws`
- **Table:** `job_post` (auto-created by Hibernate)

### DB Table Schema (`job_post`)

| Column | Type | Description |
|--------|------|-------------|
| post_id | integer (PK) | Unique job ID |
| post_profile | varchar(255) | Job title |
| post_desc | varchar(255) | Job description |
| req_experience | integer | Years of experience required |
| post_tech_stack | varchar[] | Array of required technologies |

### Connecting pgAdmin to RDS
1. Open pgAdmin → Add New Server
2. Host: `<your-rds-endpoint>.rds.amazonaws.com`
3. Port: `5432`
4. Database: `Spring_Aws`
5. Username: `postgres`
6. Password: `<your-rds-password>`

> ⚠️ Make sure RDS security group has inbound rule: **Port 5432 open** for your IP

---

## 📝 application.properties

```properties
spring.application.name=spring-boot-aws

spring.datasource.driver-class-name=org.postgresql.Driver
spring.datasource.url=jdbc:postgresql://<RDS-ENDPOINT>:5432/Spring_Aws
spring.datasource.username=postgres
spring.datasource.password=<YOUR_PASSWORD_HERE>

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
server.port=5000
```

> ⚠️ **Never commit your real password to GitHub!** The password field is left blank intentionally.

---

## 🧪 Testing with Postman

### 1. Load Data first (required!)
```
GET /load
```

### 2. Get All Jobs
```
GET /jobPosts
```

### 3. Add a New Job
```
POST /jobPost
Content-Type: application/json

{
  "postId": 6,
  "postProfile": "DevOps Engineer",
  "postDesc": "Experience with CI/CD pipelines and cloud infrastructure",
  "reqExperience": 4,
  "postTechStack": ["Docker", "Kubernetes", "Jenkins", "AWS"]
}
```

### 4. Update a Job
```
PUT /jobPost
Content-Type: application/json

{
  "postId": 1,
  "postProfile": "Senior Java Developer",
  "postDesc": "Updated description",
  "reqExperience": 5,
  "postTechStack": ["Core Java", "Spring Boot", "Microservices"]
}
```

### 5. Delete a Job
```
DELETE /jobPost/1
```

### 6. Search Jobs by Keyword
```
GET /jobPosts/keyword/Java
```

---

## ☁️ AWS Deployment Steps

### Step 1 - Build JAR
```bash
mvn clean package
# Output: target/springboot-aws-rds.jar
```

### Step 2 - Create AWS RDS Instance
1. AWS Console → RDS → Create Database
2. Engine: **PostgreSQL**
3. Template: **Free tier**
4. Enable **Public access**
5. Security group: open **Port 5432**
6. Note the **endpoint URL** after creation

### Step 3 - Connect pgAdmin to RDS
1. Add new server using RDS endpoint
2. Create database `Spring_Aws`
3. Hibernate auto-creates `job_post` table on first app run

### Step 4 - Deploy to Elastic Beanstalk
1. Elastic Beanstalk → Create Environment
2. Platform: **Java (Corretto 21 on Amazon Linux 2023)**
3. Upload: `springboot-aws-rds.jar`
4. Configure IAM service role and EC2 instance profile
5. After ~5 mins → get your public domain URL

### Step 5 - Verify Deployment
```
GET http://<beanstalk-domain>/load      ← Load initial data
GET http://<beanstalk-domain>/jobPosts  ← Verify response
```

---

## 💰 AWS Cost Warning

| Service | Free Tier | Notes |
|---------|-----------|-------|
| Elastic Beanstalk | Free | EC2 underneath costs money |
| EC2 (t2.micro) | 750 hrs/month | 12 months only |
| RDS (db.t3.micro) | 750 hrs/month | 12 months only |
| RDS Storage | 20GB free | |

> ⚠️ **Terminate both Elastic Beanstalk environment AND RDS instance when not in use to avoid charges!**

---

## 🔧 .gitignore

```
target/
*.jar
.idea/
*.iml
.mvn/
```

---

## 👤 Author
**Chetanjogi**
- GitHub: [@chetanjogi](https://github.com/chetanjogi)

---

## 📚 What I Learned
- Building a full CRUD REST API with Spring Boot
- Spring Data JPA with PostgreSQL
- Using Lombok to reduce boilerplate code
- Setting up and connecting to AWS RDS (managed cloud database)
- Connecting pgAdmin to a remote RDS instance
- Custom JPA query methods for keyword search
- Deploying a Spring Boot + Database app on AWS Elastic Beanstalk
- Testing all REST operations (GET, POST, PUT, DELETE) with Postman