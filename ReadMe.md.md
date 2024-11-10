# ReadMe.md

## Links:

Github Repo: [GM Screen GitHub](https://github.com/Deerk1ng/GMScreen)

Live Link: [Live Link](https://guild-meet.onrender.com/)

## Technology Used
This website uses a combination of many languages, frameworks, and packages to create a working backend API and frontend website. Some of these technologies include
* Python
* Flask
* SQL Alchemy
* React
* Redux
* AWS 

## Set Up
### Getting started

1. Clone this repository (only this branch).

2. Install dependencies.

   ```bash
   pipenv install -r requirements.txt
   ```

3. Create a __.env__ file based on the example with proper settings for your
   development environment.

4. Make sure the SQLite3 database connection URL is in the __.env__ file.

5. This starter organizes all tables inside the `flask_schema` schema, defined
   by the `SCHEMA` environment variable.  Replace the value for
   `SCHEMA` with a unique name, **making sure you use the snake_case
   convention.**

6. Get into your pipenv, migrate your database, seed your database, and run your
   Flask app:

   ```bash
   pipenv shell
   ```

   ```bash
   flask db upgrade
   ```

   ```bash
   flask seed all
   ```

   ```bash
   flask run
   ```

7. The React frontend has no styling applied. Copy the __.css__ files from your
   Authenticate Me project into the corresponding locations in the
   __react-vite__ folder to give your project a unique look.

8. To run the React frontend in development, `cd` into the __react-vite__
   directory and run `npm i` to install dependencies. Next, run `npm run build`
   to create the `dist` folder. The starter has modified the `npm run build`
   command to include the `--watch` flag. This flag will rebuild the __dist__
   folder whenever you change your code, keeping the production version up to
   date.

## Features

### Character Sheet

### Events
![image](https://github.com/user-attachments/assets/55f34428-4489-49cc-8d9b-d4289d12821a)
---
![image](https://github.com/user-attachments/assets/e6c2532c-3cc4-40dc-8006-c125abeb7f47)
---
![image](https://github.com/user-attachments/assets/d3fe268c-235c-4ed7-9425-4fe0a0595ff4)

## Attend Event
![image](https://github.com/user-attachments/assets/91eb569e-d59b-47a9-be4a-b3f200fa9476)
---
![image](https://github.com/user-attachments/assets/46c1ec7b-156c-4ba0-af2e-7603ab7a8c1c)
---
![image](https://github.com/user-attachments/assets/b69412fe-1d37-459a-8b63-88655a1b4402)

## Future Features
* Campaign creation and invitations
* GM Reference tables
* Loot Tables and Encounter Tables
* Wiki style World Atlas