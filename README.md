# Salita
A Tagalog learning web app for beginners

# Video demo: https://youtu.be/rL-KVKnOZVg

# Description
Salita is a beginner friendly Tagalog learning web app built using Python, Flask, HTML, CSS, JavaScript and vanilla web technologies. It makes language acquisition accessible, visual, and engaging to interact with. It uses the Web Speech API for native audio pronunciation across all topics present. It focuses on 4 main topics: Food, people and their nature, greetings and polite expressions. I designed this web app for people interested in learning the language, especially those who are planning on travelling to the Philippines. Tagalog learning tools are very few out there and it's quite hard to find them. Plus, when you come across one, it's not aesthetically pleasing hence not fun to learn from. As an A1 level learner of the language, I decided to create this web app. I got inspired to make it pixelated by websites like Codedex.

### How the Application Works
The backend of this project is built by Python and Flask. Flask handles the routing paths and serves the HTML pages. On the frontend, I used HTML, CSS and JavaScript. Each topic page contains its own vocabulary data stored in a JavaScript array. When the page loads, the first card is displayed. The Next and Previous buttons update the content by changing the current index in the array to the next. The Speak button uses the Web Speech API to read the Tagalog text aloud. The computer or laptop settings for TTS have to have a Filipino voice so that the words in Tagalog can be correctly pronounced like they are supposed to be.

I decided to keep the vocabulary data in JavaScript rather than a heavy SQL database because the project is relatively small and simple. The development process was therefore faster and the application remained lightweight. Using the Web Speech API instead of a paid text-to-speech service also allowed the pronunciation feature to work without requiring external API keys.

### File Structure and Purpose

**template/app.py**: This is the main Flask application file. All routes for the home page and the other 4 files are defined. Each route renders the corresponding HTML template to the client browser.

**template/home.html**: This is the homepage of the application. There's a project title which is defined alongside navigation buttons leading directly to the four topics.template/greetings.html: It shows the greetings in Tagalog, the translation for those greetings in English and even their use in a sentence for the learner to understand. For example, kumusta, which means hello. It displays them in flashcard style.

**template/food.html**: Teaches common phrases used during mealtime and ordering meals and how to use them. For example, pagkain which means food.

**template/polite.html**: Teaches about the common polite phrases used in Tagalog especially the use of "po", which is mostly used after certain words to show respect.

**template/people.html**: Teaches about different people such as relatives and how to describe those people with adjectives. (Mabait Ang lola ko = My grandmother is nice.)

**speech.js**: Contains the Web Speech API logic which uses a natural Tagalog voice so that the words are correctly pronounced in the accent.

**static/style.css**: Contains the fonts, colors, aesthetics and flashcard designs of the entire page layout.

**README.md**: Contains the description, steps taken during the making of the project, file structure purposes and their purposes, how the project works and whether the project has any AI use in it.

### Design Decisions

I decided to make it usable on guest mode, no login required, to reduce the delay of the learners with login methods. I limited the number of words per topic to make it easy for the reader to grasp the ones present. I limited the JavaScript features used to make coding easy and understandable. I only used dictionaries, various event listeners and speech synthesis. I didn't want it to be plain Javascript as it would be a whole lot of heavy work. The architecture relies on structural simplification to guarantee optimal user experiences.

### Use of Artificial Intelligence
I used Grok AI mostly to help me debug Flask and static routing issues that came my way. I also used it to download a python3 environment on my vs code to give me access to Flask. I used Google AI to help me figure out a way of making the words in Tagalog get pronounced in a natural Filipino accent from the Web Speech API. These technical integrations helped resolve the layout bottlenecks and configuration errors quickly during development. This streamlined approach ensured everything functions perfectly across different web screens.



