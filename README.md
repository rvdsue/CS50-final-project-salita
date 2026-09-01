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

**template/home.html**: This is the homepage of the application. There's a project title which is defined alongside navigation buttons leading to different topics.

**template/greetings.html**: It shows the greetings in Tagalog, the translation for those greetings in English and even their use in a sentence for the learner to understand. For example, kumusta, which means hello. It displays them in flashcard style.

**template/food.html**: Teaches common phrases used during mealtime and ordering meals and how to use them. For example, pagkain which means food.

**template/polite.html**: Teaches about the common polite phrases used in Tagalog especially the use of "po".

**template/people.html**: Teaches about different people like relatives and how to describe those people with adjectives.

**speech.js**: Contains the Web Speech API which uses a Tagalog voice so that the words are correctly pronounced in the accent.

**static/style.css**: Contains the fonts, colors and flashcard designs of the page.

**README.md**: Contains the description, steps taken during the making of the project and how it works.


### Design Decisions
I decided to make it usable on guest mode, to reduce the delay of the learners with login methods. I limited the number of words per topic to make it easy for the reader to grasp the ones present. I limited the JavaScript features used to make coding easy and understandable.

### Use of Artificial Intelligence
I used Grok AI mostly to help me debug Flask and static issues that came my way. I also used it to download a python3 environment on my vs code to give me access to Flask. I used Google AI to help me figure out a way of making the words in Tagalog get pronounced in that accent.



