This is the onboarding guide for anyone setting up NEXUS CORE locally.

Include:
1. Prerequisites: Java 21, Maven, Git, Docker Desktop.
2. Clone repository.
3. Start PostgreSQL.
4. Configure environment variables.
5. Build and test.
6. Start the Spring Boot application.
7. Verify the health endpoint.
8. Troubleshooting common setup errors.
Use the commands already documented in the README. For Windows PowerShell, include the Windows-specific equivalents:

````
git clone https://github.com/TECHTUNE-I-T-SOLUTIONS/nexus-core.git
cd nexus-core

docker compose -f infrastructure/docker-compose.yml up -d

cd backend
Copy-Item .env.example .env

.\mvnw.cmd clean verify

.\mvnw.cmd spring-boot:run
````