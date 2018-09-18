Full steps to get everything set up to run the site locally can be found here: https://github.com/IBM/design-system-website/wiki/Updating-content-on-carbondesignsystem.com

This is just the workflow once things are set up to let you update and view content changes locally with optional instructions if you need to work from a branch other than master as the base.

## View site locally
* Open up VSCode
* Open up the website project
* **[OPTIONAL]** Switch to `a11y-updates` branch 

￼￼![image](https://user-images.githubusercontent.com/2753488/45694469-f2b58800-bb24-11e8-920d-9415b791b5b4.png)

* Open terminal
* Run `yarn dev` 

￼![image](https://user-images.githubusercontent.com/2753488/45694495-fba65980-bb24-11e8-8edf-a0e045d4c3bb.png)

* Open localhost:3000 to view website in browser

## Make site updates locally
* Open VSCode
* Create new branch and name something that makes sense :)

￼![image](https://user-images.githubusercontent.com/2753488/45694504-fea14a00-bb24-11e8-8222-c44d03c00f43.png)

* Make changes in content folder
* Reload browser to see changes

## Commit Changes
Click on GitHub icon on side nav
Add comments and click checkmark

￼![image](https://user-images.githubusercontent.com/2753488/45694510-0234d100-bb25-11e8-9d94-4ab43a827a2e.png)

Click “Yes”

￼![image](https://user-images.githubusercontent.com/2753488/45694513-052fc180-bb25-11e8-951e-627dbf796038.png)

## Push Changes
Run `git push` from terminal The first time you do this is will give you and error, just copy what it says and do it again. You should only have to do this the first time you push a change
￼![image](https://user-images.githubusercontent.com/2753488/45694517-07921b80-bb25-11e8-8497-79555938abe6.png)
 
## Open new pull request
* Go to GitHub in a browser https://github.com/IBM/design-system-website/
* “New Pull Request” button
* Click “Compare across forks”
* Leave base fork default, and set the branch if needed 
* Choose your fork to compare from and the new branch you created

![image](https://user-images.githubusercontent.com/2753488/45694526-0b25a280-bb25-11e8-8080-f07de4842673.png)

* Add any comments you want describing the PR
* Click green “Create Pull Request” button





