# Project Proposal: Burst Your Bubble
**Members:** Tate Bosler, Ritvik Kar, Aidan White, Kaixing Wu

## Vision
_Your vision for your project. The original idea might come sources that you have read, but you may or may not be deviating from that plan._

**Vision:** Eliminate the spread of misinformation and echo-chambers in mass media consumption

**Mission:** Deliver a balanced source of perspectives from across the spectrum, to gain global insight on issues.

**Strategy:**
* Learn and alert an individual of their stance and bias toward a topic
* Provide them with balanced news from a diverse set of opinions on that topic
* Create mutual awareness between people who differ in worldviews and engage them in educated and civil discourse

**Objectives:**
* Recognize a person’s biases and selection preferences
* Expose them to a set of diverse opinions readily 
* Create a community for them to engage with and expand their thinking

**Values:** Transparency, Discourse, Balance

## Description
_A more detailed description of your project, describing what architecture, algorithms, and approaches you'll be using._

Today’s media interfaces present social opinions to us with a monotone composition. The lack of balance and diversity in content has created filter bubbles all around us, leading to a loss of common understanding. Admittedly, getting our news from various social media sources is much better than relying on one or two TV networks or newspapers but their relevance based algorithmic approach isn’t cutting it.

The goal here is to build a complete picture of any news article, and not just alternative perspectives. The obvious approach, showing people an article opposing their views has been proven to aggravate polarization. By presenting opinions as other or opposing, we alienate those groups and deepen the divide. Our solution approaches the problem by showing a range of perspectives and making the reader aware of where in that range their beliefs lie. To be clear, the primary aim is not to curate what news articles the reader gets exposed to, rather it is to show a balanced stream of information to provide 1) a global perspective on topics, and 2) help the user recognize where their stance lies.

This is a big task and we’re going to have to break it up into phases to complete it.

**Phase 1: The Algorithm**

The core of this project is to be able to understand a users stance on particular topics. There are two parts of this goal: the user's stance and the article’s stance.

**Recommendation Pipeline**
For the first case, we’re going to need data to begin understanding user interests, patterns of interaction with various topics, and direct opinions. Such data is readily available in a combination of two sources: Google and Facebook. While Facebook data does a great job of helping us understand user intent and gives a more direct voice, Google allows us to learn about their searching patterns and biases. To start this, we need our users to log in with BOTH their Facebook and Google Accounts. We use Facebook (Graph API) and Google Search API’s to collect user behavior information. What is key here is that we, very explicitly, tell the user what we’ve learned about them and what data we’re using. Graph API will allow us to learn all user performed actions and feed content. Google API will help us understand their search interactions and topic selections.  By learning about the user's stance on a topic, we can avoid fueling an existing bias and also surface “opposing” biases. After collecting a user’s information through Google and Facebook and asking them to rate how much they agree with a predetermined set of headlines, we will run this information through a machine learning model (using technologies such as TensorFlow and SKLearn) to predict the user’s opinions on a variety of articles and topics, and how likely they are to agree to a particular article or stance.

As for the articles, we will gather them from one of or more news article APIs. Simply having the article on hand isn’t going to be enough, we’ll need to classify the articles based on their stance on a topic too. We run these articles through our classifier to determine their stance in order to compare to the user’s and provide diverse recommendations (NLP - Python and TensorFlow + SKLearn). We will use Chi-Square tests and a Term Frequency-Inverse Document Frequency (TF-IDF) analysis to help determine where an article stands, and whether key terms influence an article’s predicted standing or the predicted probability of the user’s agreement with an article.

A note here: the topics we show in this application are going to be the same for every user. We’re going to use the Twitter API to pull trending hashtags and display articles and opinions for those relevant topics. We’re doing this in order to maintain a difference between our feed approach and the general way feeds are done on most social media apps. 

These calculations are going to have to update as the user interacts with our interface. Once a user reads an article/opinion, we’ll leverage various feedback techniques to calculate the loss between predicted feedback and actual feedback to retrain the User Prediction network mode and refine user label.

**Phase 2: The Application**
For this project to get the widespread exposure that we want, we’ve decided to move forward with a Web App implementation.

**Why?**

* Platform Agnostic - Anyone, anywhere. That’s how we see the usage of our application. We don’t want this project to be a “quiz” or one-time page that users visit, see some facts about themselves and leave. We’re optimizing for user retention and growth, therefore we want this to be easily available to everyone and present insight and value upfront.
* No need to install updates - We’re going to want to iterate on this project and don’t want installing an update to be an issue. Additionally, we’re going to be performing calculations to re-calibrate user preferences and the classifier model and that’ll be more effective if we can do everything on the cloud.
* Strong live analytics - When users are connected to a web application, it’s much easier to collect interaction data and build a analytics platform. By doing this we can learn how people are using the application and improve our features.

The feed in our application is going to be optimized to inform the user on current topics, as compared to recommendations based feed. Since our objective is to expose people to new topics and perspectives, we’re not going to customize the feed topics for each user. Instead, we’ll have a spectrum of opinions for a series of trending articles and recommend the opinions based on what we learn of the user’s biases. Again we’re avoiding the “other” opinion methodology due to its unintended polarizing effects. We’ve chosen to focus only on trending topics since these are the topics that people talk most about and are most susceptible to filter bubbles and false information.

## Lit. Review
_A literature review. How extensive or brief this is depends heavily on the project; you may have one or two papers that summarize the whole thing, or you might be drawing from a variety of places._

**Burst Your Bubble! An Intelligent System for Improving Awareness of Diverse Social Opinions:**

Abstract: Social media users are overloaded with diverse opinions by people with opposing stances. Previous research shows that people often look for opinions that reinforce their pre-existing beliefs and stances, which may lead to social polarization. Traditional social media present opinions in a linear list format, which not only lacks structures for people to explore diverse viewpoints but also aggravates their selective exposure to agreeable opinions. To address this problem, we designed an intelligent system that improves awareness of diverse social opinions by providing visual hints and recommendations of opinions (e.g. news articles and comments) on different sides with different indicators. We evaluated our system with news articles about Obamacare repeal issue and their corresponding user comments from Facebook. Results demonstrate that our system could increase people’s awareness of their stances and opinion selection preferences, which mitigates selective exposure and thereby leads to a more balanced perception of social opinions.

Reason: This paper is the foundation of our comps project and we should all read through and understand the methods and algorithms. Moreover, we should be critical and creative after reading this paper, to figure out the plans of our comps project. 

**Current State of Text Sentiment Analysis from Opinion to Emotion Mining**

Abstract: Sentiment analysis from text consists of extracting information about opinions, sentiments, and even emotions conveyed by writers towards topics of interest. This paper presents the state-of-the-art methods and propose the following contributions: (1) a taxonomy of sentiment analysis; (2) a survey on polarity classification methods and resources, especially those related to emotion mining; (3) a complete survey on emotion theories and emotion-mining research; and (4) some useful resources, including lexicons and datasets.

Reason: This paper is a comprehensive survey on almost all possible ways to do Text Sentiment Analysis of Opinion Mining. We should read it through and get a general sense of the current technique of Text Sentiment Analysis.

**A survey on opinion mining and sentiment analysis: Tasks, approaches and applications**

Abstract: In the last one and half decades, research communities, academia, public and service industries are working rigorously on sentiment analysis, also known as, opinion mining, to extract and analyze public mood and views. In this regard, this paper presents a rigorous survey on sentiment analysis, which portrays views presented by over one hundred articles published in the last decade regarding necessary tasks, approaches, and applications of sentiment analysis. This survey covering published literature during 2002–2015, is organized on the basis of sub-tasks to be performed, machine learning and natural language processing techniques used and applications of sentiment analysis. 

Reason: This paper is another very comprehensive survey on the opinion mining and sentiment analysis. It introduces more about the applications and presents open issues, along with a summary table of a hundred and sixty-one articles.  We can use it as a tool to search what methods we want to use and find the corresponding paper easily.

**Sentiment Analysis of Social Network Data for Cold-Start Relief in Recommender Systems**

Abstract: Recommender systems have been used in e-commerce to increase conversion due to matching product offer and consumer preferences. Cold-start is the situation of a new user about whom there is no information to make suitable recommendations. Texts published by the user in social networks are a good source of information to reduce the cold-start issue. However, the valence of the emotion in a text must be considered in the recommendation so that no product is recommended based on a negative opinion. This paper proposes a recommendation process that includes sentiment analysis to textual data extracted from Facebook and Twitter and present results of an experiment in which this algorithm is used to reduce the cold-start issue.

Reason: This paper is similar to our project -- they also use user social network data to produce product recommendation, the only difference is that it recommends products instead of news articles.

**Social Emotion Mining Techniques for Facebook Posts Reaction Prediction**

Abstract: As of February 2016 Facebook allows users to express their experienced emotions about a post by using five so-called `reactions'. This research paper proposes and evaluates alternative methods for predicting these reactions to user posts on public pages of firms/companies (like supermarket chains). For this purpose, we collected posts (and their reactions) from Facebook pages of large supermarket chains and constructed a dataset which is available for other researches. In order to predict the distribution of reactions of a new post, neural network architectures (convolutional and recurrent neural networks) were tested using pre-trained word embeddings. Results of the neural networks were improved by introducing a bootstrapping approach for sentiment and emotion mining on the comments for each post. The final model (a combination of neural network and a baseline emotion miner) is able to predict the reaction distribution on Facebook posts with a mean squared error (or misclassification rate) of 0.135.

Reason: This paper introduces a model that can predict the distribution of reactions of a new post. It will be very helpful for us to use this method to predict the reaction of the user after reading the article and make more accurate model of the users.

## Roadmap
_A roadmap for your task. Explain what steps need to be done to get you from where you are to a complete project. Include your best estimates regarding timing; indicate what you think will happen when._

Our first step will be to research, design and implement the algorithms required for our project. This will also require collecting data about users and articles in order to train our machine learning models. This step will probably be the most difficult and time-consuming part of our project, and we will dedicate a large chunk of our fall term work towards this aspect. Once we have decided on and created our algorithms for determining the stances of both users and articles based on the data we have obtained, we will need to integrate the system into our backend web server so that we will be able to communicate this information with our interface. We will also need to design, prototype and test interfaces and build them out to work with our back-end service.  

**[Detailed Roadmap [Fall 2018]](https://docs.google.com/spreadsheets/d/198RNz6fWLTbgCzBIU9zOJwVHV0aLOzAEtvekdiHRmMI/edit?usp=sharing)**

**Broad Roadmap:**

Fall Term:

Data collection

Algorithm & machine learning research, design, and development 

Initial interface design and prototyping


Winter Term: 
Integration of machine learning models with web infrastructure

Interface development

Refinement and polish

Prioritization

## Software, Hardware, Platform, etc.
_An estimate of what software, hardware, platforms, etc., you might need._

Our project is a web application, and as such we’ll need a web server to host the final project on. The underlying software is Python or Python libraries, and so can be installed freely (both in terms of the permissive licenses available, and that there are no financial costs required to install Python). Our application’s storage requirements are approximately 10 GB (this allows up to 800,000 articles at approximately 10 KB each, and up to 2 GB for supporting software such as the TensorFlow model, Flask server, and TensorFlow, Flask, and Python libraries themselves).

## Final Deliverable
_A description of your final deliverables._

We’ll be delivering a web application to achieve the vision outlined in the document.