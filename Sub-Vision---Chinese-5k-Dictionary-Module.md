#Dictionary Vision

Any language learning app needs a dictionary in the backend that can serve the app. If you're going to teach people 5000 characters you will need those 5000 in a database and the ability to serve translations and definitions. Relying on external API's would limit customisation and fit which may cause problems down the line - creating your own will allow me to control my own API for my apps various other modules and tailor output to my needs. 

Starting with the dictionary will allow me to get experience working with Chinese characters in mongDB, JavaScript and related npm packages. So it's a good stepping stone into the rest of the project.

###Target users & market
Main user is my own application. However other users as defined in the overall project vision should be able to use the dictionary as a standalone feature/app. 

There is a market for dictionaries of course however that is not the intended target for the app. Dictionary companies are good at what they do and there are a few good free online dictionary apps that do 80% of what i want my app to do. 

##Existing Dictionaries

Currently the best Chinese learners dictionaries are;
##Pleco
An iOS/Android application. Key strength is Pleco's partnership with numerous dictionary companies that allows Pleco to sell their dictionaries via the app. So in one search i can simultaneously lookup same char in several dictionaries and view several word definitions. 

##Line dict
Clean interface and access to Collins newly released Chinese dictionary API, serving them excellent sentences and word definitions. 

##PinPinchinese.com 
Excellent search, interface, design and StackExchange integration. Community editing features may help in the long run. This app is 80% of what i need.


The weakness in the above apps is that all of them are too similar to traditional dictionaries. A dictionary isn't only designed for learners, it's designed as a general reference tool. However, a _learners_ dictionary has a slightly different use case compared to general reference. 

None of the above apps enables you to filter example sentences based on your Chinese level - reading Chinese examples that are way above your current level isn't helpful. 

They also quickly show you the English translation, before giving you a chance to try and learn meaning and context using Chinese-Chinese. Dropping English as a "crutch" in your learning process is an important step. 

All of them uses sense-for-sense translation. 我明天要到上海去买东西。 Translates to "I wan't to go buy stuff in Shanghai tomorrow". However, if you translate word for word what it actually says is "Me tomorrow want to Shanghai go buy stuff". So if you only rely on sense-sense translations it'll be difficult to get into Chinese grammar pattern and sentence structure which is very different from English.


##Base Features

###Search
Unified search which lets the user type either pinyin english or characters to search for words in the same search box. 

###Translation types
Sense-sense translations and word by word translations can be revealed if needed. 

###Example sentence leveling
All examples sentences are sorted by HSK level. So for HSK 1 for instance only sentences comprised of the 100 most frequently used characters are shown. HSK 3 only 300 most frequent etc. 


##Technology

###NPM Packages
https://www.npmjs.com/package/hanzi

