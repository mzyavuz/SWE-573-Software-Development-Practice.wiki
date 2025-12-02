In this page, I will document my studies and research about:

1) [Git](#Git)
2) [Wikidata](#Wikidata)
3) [Docker](#Docker)
4) [Unit Test](#UnitTest)

<br>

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
$ git commit -m "Your message about the work you have done."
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

Firstly, both Wikipedia and Wikidata are free to use and they belong to Wikimedia (a non-profit organization). [Wikidata](https://www.wikidata.org/wiki/Wikidata:Introduction), is a collecting structured data to provide support for [Wikipedia](https://en.wikipedia.org/wiki/Wikipedia), [Wikimedia Commons](https://en.wikipedia.org/wiki/Wikimedia_Commons) and the other [Wikis](https://en.wikipedia.org/wiki/Wiki) of the [Wikimedia movement](https://www.wikidata.org/wiki/Help:Wikimedia), and to anyone in the world who has access to the Internet <sup>[[1]](#2)</sup>. On the other hand, Wikipedia is an encyclopedia contains articles written for humans to read. Wikidata doesn't contain articles, it is a database/index card contains specific, structured pieces of data.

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
The Wikibase(Wikidata) REST API is an OpenAPI-based interface that lets applications interact with, retrieve, and edit Items, Properties, and Statements on Wikidata <sup>[[2]](#3)</sup>. Shortly, this REST API allows different software applications to read, write, and edit the data stored in Wikidata.

### Use of API
You can see the technical reference and document of Wikibase REST API at this [website](https://doc.wikimedia.org/Wikibase/master/js/rest-api/#/OpenAPI%20document/getOpenApiDoc). 
> You have to create a OAuth2.0 client and apply API access OR you can login your Wikimedia.org account then create a personal API KEY <sup>[[3]](#4)</sup> in order to create items (for POST, PUT and DELETE methods)

Let's summarize the endpoints and its responses<sup>[[4]](#5)</sup>:

Base URL: https://www.wikidata.org/w/rest.php/wikibase/

#### GET ITEM
Endpoint:
~~~
GET /v1/entities/items/{item_id}  
~~~

Response:
```json
{
  "type": "string",                    
  "labels": {
    "[language_code]": "string"     
  },
  "descriptions": {
    "[language_code]": "string"      
  },
  "aliases": {
    "[language_code]": ["string"]     
  },
  "statements": {
    "[property_id]": [             
      {
        "id": "string",             
        "rank": "normal|preferred|deprecated",
        "property": {
          "id": "string",            
          "data_type": "string"       
        },
        "value": {
          "type": "value|novalue|somevalue",
          "content": "string|object"   
        },
        "qualifiers": [...],           
        "references": [...]          
      }
    ]
  },
  "sitelinks": {
    "[site_key]": {               
      "title": "string",             
      "url": "string"                 
    }
  }
}
```
**EXAMPLE:**
~~~
GET https://www.wikidata.org/w/rest.php/wikibase/v1/entities/items/Q937
~~~
> The item_id parameter should start with 'Q'

Response:
```json
{
  "type": "item",
  "labels": {
    "en": "Albert Einstein",
    "de": "Albert Einstein",
    "fr": "Albert Einstein",
    "es": "Albert Einstein"
  },
  "descriptions": {
    "en": "German-born theoretical physicist",
    "de": "deutscher Physiker",
    "fr": "physicien théoricien"
  },
  "aliases": {
    "en": ["Einstein"]
  },
  "statements": {
    "P31": [...],
    "P106": [...],
    "P569": [...]
  },
  "sitelinks": {
    "enwiki": {
      "title": "Albert Einstein",
      "url": "https://en.wikipedia.org/wiki/Albert_Einstein"
    }
  }
}
```
#### GET PROPERTY 
Endpoint:
~~~
GET /v1/entities/properties/{property_id}
~~~

Response:
```json
{
  "id": "string",                
  "type": "property",                
  "datatype": "string",              
  "labels": {                   
    "language_code": {                
      "language": "string",            
      "value": "string"               
    }
  },
  "descriptions": {                   
    "language_code": {                
      "language": "string",        
      "value": "string"             
    }
  },
  "aliases": {                        
    "language_code": ["string"]       
  }
}
```
**EXAMPLE:**
~~~
GET https://www.wikidata.org/w/rest.php/wikibase/v1/entities/properties/P31
~~~
> The property_id parameter should start with 'P'.

Response:
```json
{
  "id": "P31",
  "type": "property",
  "datatype": "wikibase-item",
  "labels": {
    "en": {
      "language": "en",
      "value": "instance of"
    },
    "de": {
      "language": "de", 
      "value": "ist ein(e)"
    },
    "fr": {
      "language": "fr",
      "value": "nature de l'élément"
    }
  },
  "descriptions": {
    "en": {
      "language": "en",
      "value": "that class of which this subject is a particular example and member"
    }
  },
  "aliases": {
    "en": ["is a", "is an"]
  }
}
```

#### GET SEARCH ENTITIES
Endpoint:
```
GET /v0/search/{entity_type}
```
Response:
```json
{
  "results": [                  
    {
      "id": "string",                 
      "display-label": {
        "language": "string",       
        "value": "string"           
      },
      "description": {            
        "language": "string",       
        "value": "string"         
      },
      "match": {
        "type": "label|alias|description",
        "language": "string",     
        "text": "string"         
      }
    }
  ]
}
```

**EXAMPLE:**
```
GET /v0/search/items?q=Albert+Einstein&limit=5&language=en
```
Response:
```json
{
  "results": [
    {
      "id": "Q937",
      "display-label": {
        "language": "en",
        "value": "Albert Einstein"
      },
      "description": {
        "language": "en", 
        "value": "German-born theoretical physicist"
      },
      "match": {
        "type": "label",
        "language": "en",
        "text": "Albert Einstein"
      }
    },
    {
      "id": "Q26854017",
      "display-label": {
        "language": "en",
        "value": "Einstein / Instituto de Ensino e Pesquisa Albert Einstein"
      },
      "description": {
        "language": "en",
        "value": "journal"
      },
      "match": {
        "type": "label",
        "language": "en",
        "text": "Einstein / Instituto de Ensino e Pesquisa Albert Einstein"
      }
    }
  ]
}
```
#### CREATE ITEM
Endpoint:
```
POST /v1/entities/items
```
~~~
Authorization: Bearer {your_oauth_token}
~~~
Request:
```json
{
  "labels": {                       
    "language_code": {
      "language": "string",   
      "value": "string"           
    }
  },
  "descriptions": {            
    "language_code": {
      "language": "string",          
      "value": "string"           
    }
  },
  "aliases": {                 
    "language_code": [
      {
        "language": "string",       
        "value": "string"            
      }
    ]
  }
}
```
Response:
```json
{
  "id": "string",
  "type": "item",                   
  "labels": {       
    "language_code": {
      "language": "string",
      "value": "string"
    }
  },
  "descriptions": {                
    "language_code": {
      "language": "string",
      "value": "string"
    }
  },
  "aliases": {                        
    "language_code": [
      {
        "language": "string",
        "value": "string"
      }
    ]
  }
}
```
**EXAMPLE:**
<br>Request:
```json
{
  "labels": {
    "en": {"language": "en", "value": "M.Zeynep Cakmakci"},
    "de": {"language": "tr", "value": "M.Zeynep Çakmakcı"}
  },
  "descriptions": {
    "en": {"language": "en", "value": "A person"}
  },
  "aliases": {
    "en": [
      {"language": "en", "value": "A Person"},
      {"language": "tr", "value": "Kişi"}
    ]
  }
}
```
Response:
```json
{
  "id": "Q123456789",
  "type": "item",
  "labels": {
    "en": {
      "language": "en",
      "value": "M.Zeynep Cakmakci"
    },
    "de": {
      "language": "tr", 
      "value": "M.Zeynep Çakmakcı"
    }
  },
  "descriptions": {
    "en": {
      "language": "en",
      "value": "A person"
    }
  },
  "aliases": {
    "en": [
      {
        "language": "en",
        "value": "A Person"
      },
      {
        "language": "tr",
        "value": "Kişi"
      }
    ]
  }
}
```


**References**
1. <a name="2"></a> [Wikidata:Introduction](https://www.wikidata.org/wiki/Wikidata:Introduction)
2. <a name="3"></a> [Wikidata:REST API](https://www.wikidata.org/wiki/Wikidata:REST_API)
3. <a name="4"></a> [Wikidata:REST API - Authentication](https://www.wikidata.org/wiki/Wikidata:REST_API/Authentication)
4. <a name="5"></a> [OpenAPI definition of Wikibase REST API](https://doc.wikimedia.org/Wikibase/master/js/rest-api/#/)


# Docker

## What is Docker?
Docker is a platform that uses containers to make it easier to create, deploy, and run applications.
> Containers are lightweight, contain everything needed to run the application, and let you run many containers simultaneously on a given host without relying on what's installed on the host.

Think of a container like a standardized shipping container. Just as a shipping container can hold any type of cargo and be transported by any ship or train, a Docker container packages an application and all its dependencies (code, libraries, settings, system tools) into a single, standardized unit. This unit can then be run on any machine that has Docker installed, regardless of the underlying operating system.

<img width="1233" height="651" alt="image" src="https://github.com/user-attachments/assets/a95035d8-1035-496d-918d-e6e87557cf31" />

## How can I use it?
**Consistency ("It works on my machine"):** Docker solves the classic problem where code works on a developer's computer but fails on a test or production server. Because the container includes the application and all its dependencies, it runs exactly the same way everywhere.

**Isolation:** Each container runs in its own isolated environment. This means you can run multiple applications or services on the same machine without worrying about them interfering with each other or having conflicting dependencies.

**Simplified Setup:** A new developer can get your project running with a few simple Docker commands (like docker-compose up). They don't need to manually install and configure a database, a specific version of a programming language, or other dependencies on their machine. Everything is defined in a Dockerfile and a docker-compose.yml file.

**Portability:** You can build your containerized application once and run it on any system that supports Docker, including macOS, Windows, Linux, and various cloud providers (AWS, Azure, Google Cloud).

**Lightweight:** Containers are much more lightweight and faster than traditional virtual machines (VMs) because they share the host machine's operating system kernel instead of requiring a full guest OS for each instance.

## How it can be used for Hive Project?
1. Install Docker Desktop

Before anything else, you need to have Docker installed on your computer. The best way to do this is by installing Docker Desktop. It provides the Docker Engine (the core runtime) and command-line tools like docker and docker-compose.
[Install Docker](https://docs.docker.com/get-started/get-docker/)

2. Decide Technology Stack

- Frontend: HTML/CSS/JS
- Backend: Python
- Database: PostgreSQL

3. Structure Project Directory

[How to use PostgreSQL with Docker & Python (also Web UI)](https://www.youtube.com/watch?v=nlk0QlPdbcY)

First, I have created a folder called The Hive at my repository. Then I have created docker-compose.yml file.

> When I created the docker-compose.yml file, the Visual Studio Code recommended to install Container Tools extension.

According to this video, I wrote this lines at my docker-compose.yml file:
```
services:
  database:
    image: postgres
    ports:
      - "5432:5432"
    restart: always
    environment:
      POSTGRES_USER: docker
      POSTGRES_PASSWORD: docker
      POSTGRES_DB: exampledb

  adminer:
    image: adminer
    restart: always
    depends_on:
      - database
    ports:
      - 8080:8080
```


Then I wrote this command to the terminal of the project:
docker-compose up -d

The command starts your PostgreSQL database and the Adminer database management tool, running them in the background so you can continue to use your terminal.
- docker-compose: This is the command-line tool that reads and executes instructions from your docker-compose.yml file.
- up: This sub-command tells Docker to create and start the containers for all the services defined in your file
In our case:
1) Look for the postgres and adminer images on your local machine. If they don't exist, it will download them from Docker Hub.
2) Create a container for the database service using the postgres image. It will configure it with the specified environment variables (POSTGRES_USER, etc.) and map port 5432 on your Mac to port 5432 inside the container.
3) Create a container for the adminer service. It will wait for the database container to start first (because of depends_on), and then map port 8080 on your Mac to port 8080 inside the container.
4) Create a default network that allows the adminer and database containers to find and communicate with each other.

- -d: This flag stands for "detached mode". It runs the containers in the background.

After starting the containers, the command will finish and return control of your terminal to you.
The containers will continue running in the background until you manually stop them (e.g., with docker-compose down).

<img width="1000" height="609" alt="Screenshot 2025-11-04 at 16 15 21" src="https://github.com/user-attachments/assets/1b306a28-1276-4989-8feb-1d4494c9d5d3" />
Now, you can see the containers of the Hive Project from the Docker Desktop.

Also, at the terminal:
```
[+] Running 32/32
 ✔ database Pulled                                              30.0s 
 ✔ adminer Pulled                                               20.9s 
[+] Running 3/3
 ✔ Network thehive_default       Cr...                           0.0s 
 ✔ Container thehive-database-1  Started                         0.8s 
 ✔ Container thehive-adminer-1   Started                         0.3s 
```

When you navigate to http://localhost:8080 in your web browser, you will see the Adminer login page.
To connect to your PostgreSQL database, use the following credentials on that page:

System: PostgreSQL
Server: database (This is the service name from your docker-compose.yml)
Username: docker
Password: docker
Database: exampledb
After logging in, you'll be able to manage your exampledb database directly from your browser.

<img width="694" height="609" alt="Screenshot 2025-11-04 at 16 39 10" src="https://github.com/user-attachments/assets/152eaff8-b69f-47a6-a1f3-25e41a1173b1" />

After this section, I am going to modify the files, database, tables etc. according to my Hive Project.

For example, I am going to create a table called "semantic tags" instead of students (from video).

<img width="694" height="381" alt="Screenshot 2025-11-04 at 16 42 43" src="https://github.com/user-attachments/assets/91150afe-d06e-4438-bb81-8deb1e94895d" />

Now, in order to interact with a PostgreSQL database, I have created demo.py file. (psycopg2 library is used)
```
# https://www.psycopg.org/docs/usage.html
import psycopg2

# Connect to existing database
conn = psycopg2.connect(
    database="exampledb",
    user="docker",
    password="docker",
    host="0.0.0.0"
)

# Open cursor to perform database operation
cur = conn.cursor()

# Query the database 
cur.execute("SELECT * FROM semantic_tags;")
rows = cur.fetchall()
for row in rows:
    print(row)

# Close communications with database
cur.close()
conn.close()
```
Since psycopg2 is not installed, I command "pip install psycopg2" to install it.

In order to see the rows, we need to add some of them. Therefore, I have added these lines before "# Query the database section" of the code.
```
cur.execute("INSERT INTO semantic_tags (name) VALUES (%s);", ("moving",))
```

Now, when I compile the file (with python3 demo.py) I can see the (1, 'moving') line at the terminal.


# UnitTest

## What is Unit Testing?
Unit Testing is a software testing method where individual units or components of a software—usually functions or methods—are tested in isolation to determine if they are fit for use. The goal is to validate that each unit of the software code performs as expected.

Unlike integration testing (which checks how parts work together), unit testing focuses on the smallest testable parts of an application.

## Case Study: The MemeBuilder Project

To understand unit testing in practice, we will look at the MemeBuilder application.
- Goal: A collaborative app where users submit text/images to build a meme round-by-round.
- The Class: MemeBuilder (in meme_builder.py)
- The Test Suite: TestMemeBuilder (in test_meme_builder.py)
- The Testing Framework: I used pytest, a popular testing framework for Python, due to its simple syntax and powerful features.

## The Implementation Process
My approach to testing followed a "Start Simple, Scale Up" philosophy, often mirroring the Test-Driven Development (TDD) cycle.

### Phase 1: Starting Simple
The best way to begin is by testing the most basic "happy path" (expected behavior) and simple edge cases. This builds confidence before tackling complex logic.

#### Example: Validating Input Length
I needed to ensure that meme text wasn't too short.
Test Case: test_submit_component_too_short
Logic: Submitting "NO" (2 chars) should fail.
```
def test_submit_component_too_short(self):
    # "NO" (2 chars) should return False
    result = self.builder.submit_component("bob", "NO")
    assert result is False
```

### Phase 2: Scaling to Complexity
Once the basic units were verified, I moved to testing the entire workflow. This ensures that the state of the object is maintained correctly over time.

#### Example: A Full Game Round
Test Case: test_complete_meme_three_rounds
Logic: Simulate 3 full rounds of submissions and voting to ensure the final meme has exactly 3 components.
```
def test_complete_meme_three_rounds(self):
    # Round 1
    self.builder.submit_component("alice", "WHEN YOU WRITE TESTS")
    self.builder.cast_vote("bob", "alice")
    self.builder.finalize_round()
    
    # ... (Rounds 2 & 3) ...
    
    # Verification
    assert self.builder.is_meme_complete() == True
    meme = self.builder.get_meme()
    assert len(meme) == 3
```

### Phase 3: The TDD Cycle (Fail -> Fix -> Pass)
A critical part of the process was encountering failures and fixing them. I learned that a failing test is not a mistake—it's a requirement list.

#### The Incident
When writing test_submit_valid_component, I encountered this error:
AttributeError: 'MemeBuilder' object has no attribute 'get_current_contributions'
The Fix:I realized my test expected a way to read the data that wasn't there yet. I went back to meme_builder.py and implemented the missing getter method:# Added to meme_builder.py in response to test failure
def get_current_contributions(self):
    return self.current_contributions

## Key Learnings & Best Practices

### 🛠️ Leveraging Tools
VSCode Autocomplete: I used the IDE's autocomplete features not just for speed, but for discovery. It helped suggest assert methods and structure, teaching me syntax as I typed.

### 📝 Naming Conventions
Descriptive Names: Test functions should read like sentences.Bad: test_1()Good: test_submit_empty_component_rejected()Why: When a test fails, the function name tells you exactly what broke without needing to read the code.

### 🧪 Data Selection
Realistic Scenarios: It is important to use data that reflects real usage. I used actual meme text (e.g., "WHEN THE CODE WORKS") rather than random strings like "asdf". This makes the tests easier to understand and debug.

Edge Cases: I explicitly designed tests for boundary conditions:
Empty strings ("")
Minimum length strings ("LOL")
Ties in voting (what happens if two people get 2 votes?)

## Summary

Through the development of MemeBuilder, I learned that unit tests are more than just a verification step; they are a design tool. They force you to think about how your code will be used, handle edge cases gracefully, and provide a safety net that allows you to refactor and expand your application with confidence.