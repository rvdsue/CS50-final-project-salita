# Salita
A Tagalog learning web app for beginners

# Video demo: https://youtu.be/rL-KVKnOZVg

# Description
Salita is a beginner friendly Tagalog learning web app. It focuses on 4 main topics: Food, people and their nature, greetings and polite expressions. I designed this web app for people interested in learning the language, especially those who are planning on travelling to the Philippines. Tagalog learning tools are very few there and it's quite hard to find them. Plus, when you come across one, it's not aesthetically pleasing hence not fun to learn from. As an A1 level learner of the language, I decided to create this web app. I got inspired to make it pixelated by websites like Codedex.

### How the Application Works
The backend of this project is built by Python and Flask. Flask handles the routes and serves the HTML pages. On the frontend, I used HTML, CSS and JavaScript. Each topic page contains its own vocabulary data stored in a JavaScript array. When the page loads, the first card is displayed. The Next and Previous buttons update the content by changing the current index in the array to the next. The Speak button uses the Web Speech API to read the Tagalog text aloud. The laptop settings for TTS have to have a Filipino voice so that the words in Tagalog can be correctly pronounced like they are supposed to be.

I decided to keep the vocabulary data in JavaScript rather than a database because the project is relatively small and is simple. The development was therefore faster and the application remained lightweight. Using the Web Speech API instead of a paid text-to-speech service also allowed the pronunciation feature to work without requiring API keys.


### File Structure and Purpose
**template/app.py**: This is the main Flask application. All routes for the home page and the other 4 files are defined. Each route renders the corresponding HTML template. 
**template/home.html**: 


### Design Decisions


### Use of Artificial Intelligence




