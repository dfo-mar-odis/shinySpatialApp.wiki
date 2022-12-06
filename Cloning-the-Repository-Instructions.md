1.	GitHub Account
RAP uses GitHub to version control, store, share and document all its work.  You can create an account from any GitHub page: 
 
![Picture1](https://user-images.githubusercontent.com/74926142/206002653-a39200aa-c9e0-45ca-b741-bb62c61b4f26.png)

Follow all the prompts, I would recommend using your work email to create the account unless you already have an existing account. 
Once you have your account setup, send your GitHub username, found here:  
![Picture2](https://user-images.githubusercontent.com/74926142/206002700-808b1fea-a1b5-4ab2-823c-0ca042663104.png)

to either Quentin or the ODIS section head and ask to be added to the “dfo-mar-odis" organization.
If you are not familiar with Git and GitHub go through the following resources:
GitHub: https://github.com/skills/introduction-to-github 

2.	Install R + RStudio + RTools + Git:
R and RStudio can be installed from the software center, get the latest versions available:
 
![Picture3](https://user-images.githubusercontent.com/74926142/206002761-c6336041-6197-4c88-9044-a398eec9f8d3.png)

RTools can be installed by downloading and running the .exe from their website: https://cran.r-project.org/bin/windows/Rtools/rtools42/rtools.html 
Git can be installed from https://gitforwindows.org/ 
Once the installations are complete, open RStudio and make sure that it is using the right version of R. Open the global options:
   
![Picture4](https://user-images.githubusercontent.com/74926142/206002806-9029e382-b55a-405c-b11d-f21b2fbb1223.png)

And make sure the R version is the one you just installed from the software center; it should be somewhere on the C drive:
  
![Picture5](https://user-images.githubusercontent.com/74926142/206002841-75dff246-f4ea-4441-a4ba-0e3faba75baa.png)

3.	Clone the RR Repository
In order to work with the onboarding repository, you need a local version of it on your machine.  
Open RStudio and create a new RStudio Project: 
![Picture6](https://user-images.githubusercontent.com/74926142/206002878-9c54284f-1978-44e6-b536-3d8cd8560934.png)
   
Select version control -> Git
Paste in the repository link: https://github.com/dfo-mar-odis/shinySpatialApp.git 
Select a directory of your choice: eg ~/Desktop/reproducible_reporting/ and create the project:
 
![Picture7](https://user-images.githubusercontent.com/74926142/206002968-b728c3c9-a72d-4379-af72-c8305f6cb63d.png)


Once the project is cloned, you can install the dependencies by running the following lines of code in the R console:
install.packages("remotes")
remotes::install_deps()
 
![Picture8](https://user-images.githubusercontent.com/74926142/206003010-e05cdd0a-ffc3-461f-830b-52b292031793.png)
