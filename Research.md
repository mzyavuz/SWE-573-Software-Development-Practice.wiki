In this page, I will document my studies and research about:

1) [Git](#Git)
2) [Wikidata](#Wikidata)
<br>...

# Git
Git is a free and open source distributed version control system . It can be used to manage both small or very large projects efficiently <sup>[[1]](#1)</sup>. Its website provides [documentation](https://git-scm.com/doc) and [tutorials](https://git-scm.com/docs/gittutorial) for all levels, which makes Git easier to learn.
Before getting started, make sure that git is [installed and available](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) on your computer.
## Initialize a Git Repository
**Note:** Before creating a new Git repository, make sure one does not already exist in your project.  
You can check this by running this command on your command line (terminal/shell) **from inside your project directory**:
> remove '$' before running the command.
~~~
$ pwd
~~~
It will return your directory path:
~~~console
/Users/yourName/Development/project
~~~
then to check git:
~~~
$ git status
~~~

If a repository already exists, Git will display information about the current branch and file status such as:
~~~console
On branch main
Your branch is up to date with 'origin/main'.
~~~
If it does not exist, Git will return a message like:
~~~console
fatal: not a git repository (or any of the parent directories): .git
~~~

After checking the directory, you first need to initialize a repository with:
~~~
$ git init
~~~
It will reply:
~~~console
Initialized empty Git repository in .git/
~~~
The git repository is initialized in the working directory now. You can see the .git file by using this command.
~~~
$ ls -la
~~~
## Adding Files and Making Changes
Now, you need to add all files in the project because Git needs to take a snapshot of the contents. 
~~~
$ git add .
~~~
> "." represents all files.
Then need to commit in order to permanently store the contents in the repository:
~~~
$ git commit
~~~
This will requires for a commit message so instead of that you can easily commit by using -m command:
~~~
$ git commit -m "Your message."
~~~


> **Tip:** Be sure to add any personal or sensitive files (e.g., configuration files, passwords, or local data) to a `.gitignore` file before committing, so they are not tracked by Git.

After making any changes at some files of the project:
~~~
$ git add file1 file2
~~~
This will add file1 and file2 updated contents to the index. If you want to add all updated files you can still use "." instead of writing all files.
In order to see the brief summary of the projects' situation:
~~~
$ git status
~~~
It will show the modified and untracked files (not added to index).
~~~console
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)

	modified:   file1
	modified:   file2

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.DS_Store
~~~
If you need to make any further adjustments, do so now, and then add any newly modified content to the index. Finally, commit your changes with:
~~~
$ git commit -m "Explanation of the updated files."
~~~
## Other Git Commands
If you want to get a copy of an existing Git repository:
~~~
$ git clone <url>
~~~
If you want to list the commits made in that repository.
~~~
$ git log
~~~
> It lists the commits in reverse chronological order; that is, the most recent commits show up first.

If you want to add a **new remote Git repository** as a shortname you can reference easily
~~~
$ git remote add <shortname> <url>
~~~
If you want to get data from your remote projects.
~~~
$ git fetch <remote>
~~~
If you want to share your project at a point, you have to push it upstream.
~~~
$ git push <remote> <branch>
~~~

**References**
1. <a name="1"></a> [Git Official Website](https://git-scm.com)

# Wikidata
Let's explore Wikidata and the differences between it and Wikipedia.

Firstly, both Wikipedia and Wikidata are free to use and they belong to Wikimedia (a non-profit organization). [Wikidata](https://www.wikidata.org/wiki/Wikidata:Introduction), is a collecting structured data to provide support for [Wikipedia](https://en.wikipedia.org/wiki/Wikipedia), [Wikimedia Commons](https://en.wikipedia.org/wiki/Wikimedia_Commons) and the other [Wikis](https://en.wikipedia.org/wiki/Wiki) of the [Wikimedia movement](https://www.wikidata.org/wiki/Help:Wikimedia), and to anyone in the world who has access to the Internet <sup>[[2]](#2)</sup>. On the other hand, Wikipedia is an encyclopedia contains articles written for humans to read. Wikidata doesn't contain articles, it is a database/index card contains specific, structured pieces of data.

In order to understand and examine Wikidata I asked a question to Gemini (a generative artificial intelligence chatbot developed by Google AI). 
<br>**Question:** Consider the wikipedia as an Encyclopedia, What is Wikidata?
<br>**Answer:** If Wikipedia is the encyclopedia, then Wikidata is its central fact-checking database and index card system.
<br>You can see the table to make the distinction clear:
| Feature         | Wikipedia (The Encyclopedia)                    | Wikidata (The Central Database)                            |
| --------------- | ----------------------------------------------- | ---------------------------------------------------------- | 
| Purpose         | To explain a topic in detail for a human reader.| To store specific, verifiable facts for a computer to read.|
| Format          | Prose (sentences, paragraphs).                  | Structured Data (item → property → value).                 |
| Primary Audience| Humans.                                         | Computers and software applications.                       |
| Language        | Each language has its own separate Wikipedia (English, Turkish, etc.).| A single, multilingual database that serves all languages at once.

## Wikidata REST API
The Wikibase(Wikidata) REST API is an OpenAPI-based interface that lets applications interact with, retrieve, and edit Items, Properties, and Statements on Wikidata <sup>[[3]](#3)</sup>. Shortly, this REST API allows different software applications to read, write, and edit the data stored in Wikidata.

### Use of API


**References**
1. <a name="2"></a> [Wikidata:Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction)
1. <a name="3"></a> [Wikidata:REST API](https://www.wikidata.org/wiki/Wikidata:REST_API)
