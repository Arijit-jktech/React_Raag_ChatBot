# Full Stack Chatbot application

## Technology Stack

* Frontend: React (with TypeScript)
* Backend: FastAPI (Python)
* Deployment: Docker & Docker Compose

In this project, we build a chatbot application which takes a document file (pdf, txt, docx, csv) as an input and answers user's query. The goal of this application is to accurately provide answers based on the uploaded file. This application could be used as an assistant to quickly answer questions or summarize facts from files containing large amounts of text data, making our lives easier.

## Project structure

In this project you find 2 directories

1. `backend` containing the server side **python** code
2. `frontend` containing the client side **typescript** code.

## How to run using local virtual environment 
### Backend

**Requirements**: 

* Python 3.10 or above.
* OpenAI API key 


**Important:** Make sure to rename the `.env.template` file in `backend/app` directory to `.env` and add your openai api key for error free deployment. 

#### Running the backend server

To launch the server, navigate to the `backend` directory and run:

##### `uvicorn app.main:app --reload`




#### How to launch the react app

1. Navigate to the `frontend` directory and run `npm install`
2. Then you can run:

   ##### `npm start`

   This will launch the app in development mode.\
   Open [http://localhost:3000](http://localhost:3000) to view it in the browser.







python 3.13.2 
ModuleNotFoundError: No module named 'pwd'
Upgrade langchain-community (this is fixed in newer releases)
pip install -U langchain-community
ModuleNotFoundError: No module named 'bs4'
pip install beautifulsoup4
python -m pip install beautifulsoup4
pip uninstall -y langchain langchain-core langchain-community

<!-- pip install langchain==0.0.354 -->
<!-- pip install langchain-core==0.1.23 -->
pip install langchain-community==0.0.29
run command--
uvicorn app.main:app --reload


app.main → Python path to the file

app → FastAPI object inside the file

--reload → auto restart when code changes




"# React_Raag_ChatBot" 
