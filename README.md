# CS305
Portfolio Submission
Client Summary & Software Requirements
Artemis Financial is a financial services company responsible for handling sensitive customer data. The client required its web application to follow secure software practices to ensure data integrity and secure communication. The primary issue addressed was protecting transmitted data from tampering and interception by implementing modern cryptographic standards and secure transport-layer communication. This included refactoring the application to support checksum verification and HTTPS using SSL/TLS 



.

Strengths in Identifying and Addressing Security Concerns
One area I performed well in was applying appropriate cryptographic standards and secure communication protocols. I selected the SHA-256 hashing algorithm to verify data integrity and avoided deprecated algorithms such as MD5 and SHA-1. Coding securely is critical because it prevents data manipulation, protects customer information, and reduces organizational risk. Secure software practices add value by maintaining trust, meeting compliance standards, and ensuring long-term system reliability 


.

Challenging and Helpful Aspects of the Assessment
The most challenging part of this project was executing static analysis using OWASP Dependency-Check due to restricted access to the NVD data feed. However, this was also a helpful learning experience because it demonstrated how vulnerability-scanning tools integrate into the development process and reinforced the importance of attempting static analysis even when external constraints exist 



.

Increasing Layers of Security & Future Assessment Methods
I increased security layers by implementing SHA-256 checksum verification, enabling HTTPS with SSL/TLS, and configuring the application to run securely on port 9090. In future projects, I would continue using tools such as OWASP Dependency-Check, static code analysis, and secure design principles to assess vulnerabilities and select mitigation techniques based on severity and risk impact. 



.

Ensuring Functionality and Security After Refactoring
After refactoring, I ensured the application remained functional by successfully compiling and running the Spring Boot application without errors. Functional testing confirmed the application started with SSL/TLS enabled and produced correct checksum outputs. I also re-ran security-related checks to verify that new vulnerabilities were not introduced during refactoring, confirming both functionality and security were preserved. 


.

Tools, Resources, and Secure Coding Practices Used
This project utilized SHA-256 cryptographic hashing, HTTPS with SSL/TLS, Spring Boot security configuration, Maven, and OWASP Dependency-Check. These tools and practices support modern DevSecOps workflows and will be valuable in future software development and security-focused assignments.



.

Artifacts for Future Employers
For future employers, I would present the completed secure software practices report and the refactored application demonstrating encrypted communication and data integrity verification. This artifact highlights my ability to apply industry-standard security practices, refactor code responsibly, and validate secure functionality—skills essential for secure software development roles.
