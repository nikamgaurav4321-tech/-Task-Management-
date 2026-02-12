# -Task-Management-
This is a simplified Java console-based demo for the Secure Authentication and Authorization feature of Amdox Task Management. It showcases user login with secure password hashing (using jBCrypt) and role-based access control (e.g., Admin, Editor, Viewer) to simulate permissions for task management features like assignment and reporting.
Amdox Task Management - Secure Login Demo
Description
This is a simplified Java console-based demo for the Secure Authentication and Authorization feature of Amdox Task Management. It showcases user login with secure password hashing (using jBCrypt) and role-based access control (e.g., Admin, Editor, Viewer) to simulate permissions for task management features like assignment and reporting. The project reflects Amdox's focus on innovation, efficiency, and secure team collaboration tools.

This demo is built for educational purposes and can be extended into a full web application (e.g., with Spring Boot and a database).

Features
Secure Login: User login with BCrypt-hashed passwords for protection against common attacks.
Role-Based Permissions: Hierarchical access (Admin > Editor > Viewer) to control features.
Demo Permissions: Checks for task assignment (Editor+) and progress reporting (Admin only).
Console-Based Interface: Simple prompts for username/password input and permission checks.
Extensible: Modular code for easy integration with databases or web frameworks.
Prerequisites
Java Development Kit (JDK): Version 8 or higher.
Eclipse IDE: For Java Developers (or any IDE that supports Java projects).
jBCrypt Library: Download the JAR from Maven Central (e.g., jbcrypt-0.4.jar).
Git: For cloning/uploading the repository.
Installation
Clone the Repository:

Open a terminal and run: git clone <your-repo-url>
Import the project into Eclipse: File > Import > Existing Projects into Workspace > Select the cloned folder.
Add jBCrypt Dependency:

Download jbcrypt-0.4.jar from the link above.
In Eclipse, right-click the project in Package Explorer > Properties > Java Build Path > Libraries tab > Add External JARs.
Select the JAR file and click Apply and Close.
(Alternative: If using Maven, add the dependency to pom.xml as shown in the Troubleshooting section of the code comments.)
Verify Setup:

Ensure the project compiles without errors (right-click project > Project > Clean).
If issues persist, check Java version in Properties > Java Compiler.
Running the Application
In Eclipse, right-click Main.java (in src/com.amdox.taskmanagement) > Run As > Java Application.
The console will prompt for login credentials.
Test with sample users:
Username: admin, Password: admin123 (Role: Admin - Full access).
Username: editor, Password: editor123 (Role: Editor - Can assign tasks).
Username: viewer, Password: viewer123 (Role: Viewer - Limited access).
After login, the app demonstrates permission checks for task assignment and progress reporting.
Usage
Login Flow: Enter username and password. Invalid attempts prompt retry.
Permission Examples:
Admins can assign tasks and view reports.
Editors can assign tasks but not view reports.
Viewers have no special permissions.
Extending the Code:
Add more users in AuthenticationService.java.
Integrate with a database (e.g., JDBC for MySQL) to persist users.
Convert to a web app using Spring Boot: Add @EnableWebSecurity and REST endpoints for login.
Security Notes
Passwords are hashed with BCrypt (12 salt rounds) to prevent plain-text storage and resist brute-force attacks.
In production, use HTTPS, JWT tokens, and rate-limiting for login attempts.
This is a demo—never store real credentials here. For real apps, implement password policies, multi-factor authentication, and audit logs.
Role hierarchy is simple; expand for complex permissions (e.g., via Spring Security).
Contributing
Fork the repository and create a pull request for improvements.
Report issues or suggest features via GitHub Issues.
Ensure code follows Java best practices and includes unit tests (e.g., JUnit for login logic).
