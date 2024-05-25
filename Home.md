# Git Task Documentation
## Task Overview
This task involves setting up a basic HTML project for a company website, initializing a Git repository, creating multiple branches, and managing the development workflow through branch merging and conflict resolution. The following steps detail the entire process from project setup to final code merge.

# Steps

### 1. Project Setup

* Create Directory: Create a folder named Company in your local directory.

* Open Directory: Open the Company folder in Visual Studio Code.

* Create index.html: Inside the Company folder, create a file named index.html. Ensure index.html contains a basic HTML page structure. Set the title of the page to Index | MAYIMTECH.TECH.  

* Initialize Git Repository: Initialize the project as a Git repository using the command. 
    
        git init

### 2. Create Remote Repository and Branches 

* Create Remote Repository: Create a new repository on GitHub named appropriately (e.g., CompanyWebsite).

* Add Remote Repository: Link the local repository to the remote GitHub repository: 

        git remote add origin <remote-repository-URL>
* Create Branches: Create three branches: development, testing, and production using the following commands:

        git branch development
        git branch testing
        git branch production

### 3. Commit and Push Changes
* Commit Initial Changes: Add the index.html to the staging area and commit:
       
        git add index.html
        git commit -m "Initial commit with basic HTML structure"

* Push to Development Branch: Push the initial commit to the development branch:

        git push origin development

### 4. Add About Page
* Create about.html: Create a new file named **about.html** in the **Company** folder. Add a random paragraph about a software solution provider from ChatGPT.

* Commit and Push about.html: Add, commit, and push the new page to the development branch:

        git add about.html
        git commit -m "Added about.html with content about a software solution provider"
        git push origin development

### 5. Merge Branches
* Merge Development into Testing: Checkout to the testing branch and merge development into testing:

         git checkout testing
         git merge development

* Merge Testing into Production: Checkout to the production branch and merge testing into production:

         git checkout production
         git merge testing

### 6. Develop Home Page Content
* Pull Development Branch: Pull the latest changes from the development branch:

         git checkout development
         git pull origin development

* Add Essential Sections: Research and determine essential sections for the home page. Add headings for these sections in index.html.

  Commit and push the changes:
       
        git add index.html
        git commit -m "Added essential section headings to index.html"
        git push origin development

* Merge to Testing Branch: Merge the updated development branch into the testing branch:

        git checkout testing
        git merge development

### 7. Update Section Heading in Testing
* Change First Heading in Testing: In the testing branch, change the inner text of the first heading (e.g., from "Carousel Section" to "Slider Section").

  Commit and push the change:

       git add index.html
       git commit -m "Changed first heading to Slider Section in testing branch"
       git push origin testing

### 8. Update Section Heading in Development
* Change First Heading in Development: In the development branch, change the same heading to "Hero Slider Section".

  Commit and push the change:

       git add index.html
       git commit -m "Changed first heading to Hero Slider Section in development branch"
       git push origin development

### 9. Merge and Resolve Conflicts
* Merge Testing into Development: Merge the testing branch into development and resolve conflicts:
     
       git checkout development
       git merge testing

* During the merge, resolve conflicts by accepting "Hero Slider Section".

  Commit the resolved changes:

       git add index.html
       git commit -m "Resolved conflicts and accepted Hero Slider Section"
       git push origin development







  



