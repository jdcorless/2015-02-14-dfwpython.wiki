# Pre-class Verify

-   [ ] Can I run Linux Mint VM and project?
-   [ ] Can I push/pull from Github from their network?
-   [X] Change Github password to something I can easily use in class
-   [X] Pre-fill in Etherpad (<http://mzl.la/1ziIPHG>) with lecture sections

# Version Control Tools

Table of version control tools, whether they are distributed or centralized, open source, and adoption based on an [Eclipse survey](https://ianskerrett.wordpress.com/2014/06/23/eclipse-community-survey-2014-results/).

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="left" />

<col  class="left" />

<col  class="left" />

<col  class="right" />
</colgroup>
<thead>
<tr>
<th scope="col" class="left">Name</th>
<th scope="col" class="left">D/C</th>
<th scope="col" class="left">Comment</th>
<th scope="col" class="right">Usage</th>
</tr>
</thead>

<tbody>
<tr>
<td class="left">git</td>
<td class="left">Dist.</td>
<td class="left">&#xa0;</td>
<td class="right">33%</td>
</tr>


<tr>
<td class="left">mercurial</td>
<td class="left">Dist.</td>
<td class="left">written in Python</td>
<td class="right">&#xa0;</td>
</tr>


<tr>
<td class="left">bazaar (written in Python)</td>
<td class="left">Dist.</td>
<td class="left">written in Python</td>
<td class="right">&#xa0;</td>
</tr>


<tr>
<td class="left">subversion</td>
<td class="left">Central.</td>
<td class="left">&#xa0;</td>
<td class="right">31%</td>
</tr>


<tr>
<td class="left">concurrent version system (cvs)</td>
<td class="left">Central.</td>
<td class="left">&#xa0;</td>
<td class="right">&#xa0;</td>
</tr>


<tr>
<td class="left">perforce</td>
<td class="left">Central.</td>
<td class="left">&#xa0;</td>
<td class="right">&#xa0;</td>
</tr>


<tr>
<td class="left">visual source safe</td>
<td class="left">Central.</td>
<td class="left">&#xa0;</td>
<td class="right">&#xa0;</td>
</tr>
</tbody>
</table>

# Motivate Version Control

-   Nothing is lost (like a big undo button)
-   Keeps records of who made changes when
-   Hard to accidentally overlook or overwrite someone's changes (conflicts)
-   Lab notebook of the digital world
-   Every large software development project relies on it
-   Most programmers use it for small jobs
-   Not just for software (books, papers, datasets)

# Configuration
Once per machine.

    git config --global user.name "John D. Corless"
    git config --global user.email "jdcorless@gmail.com"
    git config --global color.ui "auto"
    git config --global core.editor "nano"

Note the `git verb [options]` syntax.

# Modify-add-commit Cycle,

Draw a diagram `Repository` <- `Staging Area` <- `Working Directory`.
Explain where information is stored at each stage.
Create a repo.

    mkdir learn
    cd learn
    ls
    git init
    ls
    ls -a
    git status

Now let's add a file and commit.

    nano python.txt
    git status
    git add python.txt
    git status
    git commit -m "First commit"
    git status
    git log
    ls

Now make some changes to that file, repeat.  This time, use `diff` (compares work dir to index). Don't add file.

    nano python.txt
    git status
    git diff
    git commit -m "Another commit"

Now add, and run `diff` again (use `--staged` option to compare index to repo).

    git add
    git diff
    git diff --staged
    git commit
    git log

Next up, identify and use Git revision numbers.
Compare files with old versions of themselves (most recent version is called `HEAD`).

    git diff HEAD~1 python.txt
    git diff HEAD~2 python.txt
    git diff f22b25e3233b4645dabd0d81e651fe074bd8e73b python.txt # use hash
    git diff f22b25 python.txt # abbreviate

Restore old versions of files.

    cat > python.txt # overwrite file
    git diff # to demonstrate
    git checkout HEAD python.txt # restore file
    git checkout -- python.txt # can go

Configure Git to ignore specific files, and explain why it is sometimes useful to do so.

    mkdir results
    touch a.dat b.dat c.dat results/a.out results/b.out
    git status
    nano .gitignore
    git status
    git add a.dat # gives error message
    git status --ignored # show ignored files as well
    git add -f a.dat # to force the add

Challenge question.

    Create a new Git repository on your computer called bio. Write a three-line biography for
    yourself in a file called me.txt, commit your changes, then modify one line and add a fourth and
    display the differences between its updated state and its original state.

# Collaborating

-   Explain what remote repositories are and why they are useful.
-   Explain what happens when a remote repository is cloned.
-   Explain what happens when changes are pushed to or pulled from a remote repository.

Login to github account, create repo named `learn` (kind of like `mkdir learn; cd learn; git init` on server).
Make github repo a remote of my local.

    git remote add origin https://github.com/jdcorless/learn.git
    git remote    # show that it was added with name origin
    git remote -v # more details
    git push origin master # send data to github
    git pull origin master # no effect because no change

-   Now create a new clone of the original in a new folder
-   Create a change, push to github
-   Go to other folder, `git pull`
-   This simulates multiple people working together

# Conflicts

- With two repos above, make change to same line or nearby lines
- Try to push both to github, review error message
- `git pull` and review how edits not merged because of conflicts
- `git` stages every other change in index, up to user to resolve conflict in file
- Then `add` and `commit` modified file to make a merge commit
- If more time, could show that well separated lines don't yield conflicts

# Some Porcelain Commands

If the audience seems more advanced, use some of these commands to show more functionality.

    git hash-object python.txt # will give the SHA-1
    git cat-file -p 3fe456d    # prints that object, -t to see type
    git ls-tree HEAD           # list contents of tree object
    git rev-parse HEAD         # gives commit that HEAD refers to
    find .git/objects -type f  # list objects (f means files)
    git show 0563e4f           # shows contents of object
    git ls-files [--stage]     # show info on files in work dir or index