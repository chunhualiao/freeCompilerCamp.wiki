There are two locations that need to be checked.One is the landing page written in plain HTML, where adding a link the the page of new tutorial. The other is the page of new tutorial written in Markdown. After editing these two files, restart the Jekyll server to update the main website.

### Tutorial Page
Take the autoPar tutorial as example.
https://github.com/chunhualiao/freeCompilerCamp/blob/master/compiler-classroom/_posts/2019-07-01-rose-autopar.markdown

Create a Markdown file named ```2019-07-01-rose-autopar.markdown``` and put it in the folder ```freeCompilerCamp/blob/master/compiler-classroom/_posts```.

#### 1. Update headers

Add title, author, date and so on.

#### 2. Add content

Write freely in Markdown. For the code only for browsing, use a pair of triple backticks \`\`\` to include them.
For the code clickable and executed in the sandbox, use ```.term1``` as code snippet type.
For example, the following code ```echo HELLO``` contained in ```.term1``` code snippet will print ``HELLO`` in the sandbox terminal.

#### 3. Update sandbox docker image (optionally)

Currently in the sandbox, basic development tools have been installed, such as ```gcc```, ```llvm``` and ```vim```. If any other tool is required for number of tutorials, it might be better to add them in the docker image instead of install them manually over and over in each tutorial.
To customize the sandbox, please check [Deploy FCC to AWS](https://github.com/chunhualiao/freeCompilerCamp/wiki/Deploy-FCC-to-AWS).

## Landing Page

Check the landing page of main website. https://github.com/chunhualiao/freeCompilerCamp/blob/master/compiler-classroom/index.html




