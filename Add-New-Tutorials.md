Adding a tutorial involves two web pages.
* One is the page (tutorial page) of a new tutorial written in Markdown.  
* The other is the home page (landing page) written in plain HTML, in which you need to add a link to the page of the new tutorial.

After editing these two files, you can push the changes. The main website has a cron job to automatically update itself based on changes to this repo.

### Tutorial Page
Take the autoPar tutorial as an example.
https://github.com/chunhualiao/freeCompilerCamp/blob/master/compiler-classroom/_posts/2019-07-01-rose-autopar.markdown

You can create a new similar Markdown file named ```2019-07-01-rose-your-tutorial.markdown``` and put it in the folder ```freeCompilerCamp/compiler-classroom/_posts```. Please note that the file must follow the date-tutorial-name.markdown convention to be linked to a parent web page later. 

#### 1. Update headers

Add title, author, date and so on.

#### 2. Add content

Write freely in Markdown. 

Some special syntax: 
* For the code only for browsing, use a pair of triple backticks \`\`\` to include them.
* For the code clickable and executed in the sandbox, use ```.term1``` as code snippet type.

For example,  in the following example, ```echo HELLO``` contained in ```.term1``` code snippet will print ``HELLO`` in the sandbox terminal.

There are some built-in environment variables to faciliate the creation of command lines:
* For ROSE: $ROSE_BUILD, 
* For Clang/LLVM: $LLVM_PATH, $LLVM_BUILD, $LLVM_SRC

Sometimes you want to insert a figure into your tutorial. You need to 
* First create the figure and save it into a png file
* Upload the png file to top_dir/compiler-classroom/images
* Inside of your tutorial, add a link to the figure: 
```
![Your wonderful figure caption here](/images/your_figure_name.png)
```

#### 3. Update sandbox docker image (optionally)

Currently in the sandbox terminal, basic development tools have been installed, such as ```gcc```, ```rose```, ```llvm``` and ```vim```. If any other tool is required for your tutorials, you can either ask the visitors to install them as part of your tutorials. Or you can add them in the docker image.

To customize the sandbox, please check [Deploy FCC to AWS](https://github.com/chunhualiao/freeCompilerCamp/wiki/Deploy-FCC-to-AWS).

## Landing Page

Check the landing page of main website. https://github.com/chunhualiao/freeCompilerCamp/blob/master/compiler-classroom/index.html

To add a new tutorial for a supported compiler like ROSE, go to the ROSE section and insert a link to your tutorial page. The targeted link is the file name mentioned above without date and extension. For example, the address to ```2019-07-01-rose-autopar.markdown``` is ```/rose-autopar```. A proper title should be provided as well.

The modified section is shown as follows.
```html
<h3>ROSE</h3>
<ul>
    <li><a href="/new-directive-rose">Adding new directive in OpenMP (ROSE) &raquo</a></li>
    <li><a href="/rose-autopar">autoPar - Auto parallelization tool in ROSE &raquo</a></li>
</ul>
```

If a new class room is also needed. Then create a new section with tag ```h3``` and first and then insert the tutorial within the new section.
```html
<h3>New Classroom</h3>
<ul>
    <li><a href="/new-tutorial">A tutorial for new tool &raquo</a></li>
</ul>
```



