Welcome to the acebook-HoneyBunnies wiki!

# Day 1

### Project Set up
0. Team Name: Honey Bunnies
1. Project Seed: Catriona owns the fork
2. Documenting our learning: 
   - We agreed in starting using Wiki and create a blog once we start working on the project, we aim to write every other day. 
3. Card Wall:
   - We decided to use Git Hub Project Board (We need to update our readme file)
4. Planning Session 
   - Intro to Rails 
      - MVC
      - Rails Console
      - Active Record 

---

# Day 2

### Morning:
- Created User Stories 
- Created Entity Relationship Diagram for database
  - Users 
      - Refer to [User Stories page](https://github.com/cmb84scd/acebook-HoneyBunnies/wiki/User-Stories)
  - Posts 
      - Refer to [Model page](https://github.com/cmb84scd/acebook-HoneyBunnies/wiki/Models)
      - Refer to [Acebook.drawio](https://app.diagrams.net/#G1z56JyJ3DoXSta8DS-Y7pRynaEB4JSNL1)

### Afternoon:
- Workflow for Creating Rails Applications (Notes by Marius. Refer to [RAILS_README](https://github.com/cmb84scd/acebook-HoneyBunnies/blob/master/RAILS_README.md) on acebook-HoneyBunnies)
- Workflow Diagram -Refer to [Workflow Diagram](https://github.com/cmb84scd/acebook-HoneyBunnies) on README.md
- Set up Rubocop which includes the .rubocop.yml. Used [instagram](https://github.com/makersacademy/instagram-challenge) for reference with setting up.

# Day 3

### Morning and Afternoon:

- Set up Registration branch as a group
- Worked on first User Story:
```
As a User
So I can create my profile
I want to be able to sign up
```
- Workflow (to add)

---
# Day 4

### Morning and Afternoon  (groups of three)

  - Asif, Marius, Gareth implementation:
```
As a User
So I can view my profile
I want to be able to login
```
```
As a User
So that I can keep my profile secure
I want to be able to logout
```
   - Cat, Ed, Paula implementation: 
```
As a User - (functionality available)
So that I can express my thoughts
I want to be able to create posts
```
```
As a User
So that I can hide my embarrassment
I want to be able to delete my posts
```
```
As a User
So that I can win arguments online
I want to be able to update my posts
```

### Notes: 

Migrations/Tables modification (Added user_id as foreign key to posts table)
 - Resources 
      - (https://guides.rubyonrails.org/active_record_migrations.html)
      - [Add Foreign Key to existing table](http://www.mattmorgante.com/technology/foreignkey)
      - To resolve:
```
PG::UndefinedTable: ERROR:  relation "user_id" does not exist : ALTER TABLE "posts" ADD CONSTRAINT "fk_rails_b44e87b8f9" FOREIGN KEY ("user_id_id")   REFERENCES "user_id" ("id")
```
---
# Day 5

### Morning and Afternoon  (groups of three)

- Asif, Marius, Gareth:

1. Log in, log out implementation completed
2. Nav Bar fully functional 
3. Fix link so when you login it takes you to the posts page

- Cat, Ed, Paula: 

1. Create, Delete, Update post implementation completed
2. Link user and posts table

---
# Day 6

### Morning

- Asif, Marius, Gareth:

1. Nav Bar fully functional 
2. Fix link so when you login it takes you to the posts page

- Cat, Ed, Paula: 

1. Link user and posts table

### Afternoon 

-  Cat, Marius, Ed
1. Fixed failing tests
2. Fixed Rubocop

- Gareth, Asif, Paula

1. Likes user story
```
As a User
So that I can agree with a post
I want to be able to 'Like' it
```
---
# Day 7

### Morning and afternoon

Solved issues/errors on features tests for the views files update and delete
```
    Failure/Error: click_link 'Update Post'
     
     Capybara::Ambiguous:
       Ambiguous match, found 2 elements matching visible link "Update Post"
```
```
all(:link, 'Update Post').last.click       ---> added
```
- Cat, Paula
1. Update Wiki and Readme file requirements (morning)

- Asif, Gareth, Cat, Paula (afternoon)
1. React implementation 
     - Aim: [Views Mockup](https://github.com/cmb84scd/acebook-HoneyBunnies/wiki/Views---Mockups)
     - Useful links <https://github.com/shakacode/react_on_rails/blob/master/docs/basics/installation-into-an-existing-rails-app.md>

- Marius, Ed
1. Definition CRUD in User 

---
# Day 8

### Morning and Afternoon

- Cat, Paula
```
As a User
I want to see the app deployed
```
1. Set up Travis 
     - links used: 
     - <https://medium.com/full-taxx/how-to-setup-travis-ci-for-a-rails-application-78a453963300>
     - <https://docs.travis-ci.com/user/languages/ruby>

- Gareth, Asif, Paula (afternoon)

1. React basics
     - Render erb files/react: <https://www.youtube.com/watch?v=WzaZzruo32Y>, 
     - React and Rails: How to render each Rails item as a React Component: <http://blog.katiewomersley.com/react-and-rails-how-to-render-each-rails-item-as-a-react-component/>, 
     - How to convert a Rails (erb) view to React (jsx): <https://emersonthis.com/ideas/how-to-convert-a-rails-erb-view-to-react-jsx/>
     - React.js - A guide for Rails developers: <https://www.airpair.com/reactjs/posts/reactjs-a-guide-for-rails-developers>

- Marius, Ed 
```
As a User
So that I can show my face
I want to be able to display my profile picture
```
[Switch to Rails 5.2.4.3](https://github.com/cmb84scd/acebook-HoneyBunnies/wiki/Switch-to-Rails-5.2.4.3) required 


---
# Day 9

### Morning

REACT IMPLEMENTATION as a group:

Before:
- brew install yarn 
- Follow steps in the [link](https://github.com/shakacode/react_on_rails/blob/master/docs/basics/installation-into-an-existing-rails-app.md)

Link used:
- [Integrating React and Rails](https://cognitiveclass.ai/blog/react-on-rails-tutorial-integrating-react-and-ruby-on-rails)

### Afternoon (decided to focus on FE, like feature and app deployment)

- Marius, Ed
    - Bootstrap implementation for FE

- Paula, Cat
    - App deployment using Heroku. Visit <https://acebook-honeybunnies.herokuapp.com/>

- Gareth, Asif
    - Enabled unlike feature when post is already liked by user

# Day 10

### Morning
Loose Ends <https://github.com/cmb84scd/acebook-HoneyBunnies/wiki/Loose-ends>