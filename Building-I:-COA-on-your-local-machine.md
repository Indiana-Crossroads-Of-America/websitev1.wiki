# **I:COA README**  

_Are you looking to deploy I:COA on a server? Refer to the [Server Deployment Guide](https://github.com/Indiana-Crossroads-Of-America/website/wiki/Deploying-via-servers)._

## **Getting Started**  

Welcome to the guide on setting up and running I:COA on your local machine.  

### **Prerequisites**  

Before proceeding, ensure you have the following installed:  
- [Git SCM](https://git-scm.com/)
- [Node.js v16 (includes NPM)](https://nodejs.org/en/download/)
- Your preferred **IDE**  

### **Cloning the Repository**  

1. Navigate to an empty directory where you want to store the repository.  

2. Run the following command to clone the repository:  
   ```sh
   git clone https://github.com/Indiana-Crossroads-Of-America/indiana-crossroads-of-america.git
   ```  

3. Navigate into the project folder:  
   ```sh
   cd website
   ```  

## **Building and Launching**  

1. Install dependencies by running:  
   ```sh
   npm i
   ```
   _Note: You may see deprecation warnings; these can be safely ignored._  

2. Start the development server:  
   ```sh
   npm run serve
   ```  
   _Note: The output may contain unrelated messages. You will know the setup was successful if you see confirmation messages and can access the application at:_  
   [**http://localhost:3000/**](http://localhost:3000)  

3. Verify the application is running by opening:  
   [**http://localhost:3000/**](http://localhost:3000)  
