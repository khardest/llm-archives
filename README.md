# llm-archives

### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.

While generally the model does a good job naming and describing people in the article, it did include "Black Peanuts" as a name when realistically it is just two uppercase words next to each other. The full sentence is "A painting from his collection, “The Peanut Gallery” features the only Black Peanuts character, Franklin, reading a newspaper with Baltimore-centric headlines." I think the model was successful in naming all of the places mentioned in the story including cities, neighborhhoods, buildings etc. There also seemed to be no issues with the organizations labeled either and even prvided explanation for general groups that were not specifically named in the story. 

A collection of these entities across its archives would benefit readers ability to search for specific stories, people or topics they want to read about and refer back to from the Beat. As someone who has tried to search for articles on this page it was very difficult to find what I was looking for. An advanced search would make the website much more beneficial for readers and reporters alike. 