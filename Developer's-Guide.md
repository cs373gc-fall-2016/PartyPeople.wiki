![](https://d3ui957tjb5bqd.cloudfront.net/images/screenshots/products/59/597/597157/political_action-02-f.jpg?1438984799)
# Developer Guide
### Tools Used
##### Front End
The main tool used for Front End development in Phase 1 was **[Twitter Bootstrap](http://getbootstrap.com/)**. Bootstrap's **Carousel** functionality was used to create the home page, where the carousel displays images relating to each model and upon clicking them, the user is redirected to a table with all the instances of that model. The **DataTables** functionality was used to created the tables in the model pages, allowing for the table to be sortable in ascending or descending order by any column, as well as adding a search bar so the user can filter rows based on keywords. The **grid system** was also used throughout the application, allowing for web pages to be responsive and helping organize content. Bootstrap's **navbar** was also used to create a navigation bar with collapsible options on each page.

###### Angular2
**[Angular2](https://angular.io/features.html)** was added as the Front End framework for Phase 2. The benefits to using Angular is that the team could create dynamic web pages instead of hard coding a bunch of static pages. Angular has this concept of components, where you can tie HTML, CSS, and some TypeScript business logic all together into one directive. Two components were created for each model, one to display the models page of that model (a table with all the instances), and one component to display the details of an instance of that model. Components were also created for the header, the about page, and the home page.

Since Angular is dynamic one-page website, the team created a page with the header, and then inserted what's called a <router-outlet> tag. Whenever the user goes to a URL, Angular will parse the route and insert the appropriate component into the <router-outlet> tag, based on the routes the team previously defined.

It was noted above that DataTables was used in the static Phase 1 website. The team discovered the hard way that DataTables is not compatible with Angular, and thus we spent a lot of time trying to sort and paginate the tables using DataTables. We finally discovered that DataTables is not compatible, and switched to using [primeng](http://www.primefaces.org/primeng/#/)'s datatable functionality. 



##### Back End
The team chose to host the application using **[Amazon Web Services](https://aws.amazon.com/)** as it is more commonly used in industry. See the section below on [Hosting](https://github.com/cs373gc-fall-2016/PartyPeople/wiki/Developer's-Guide#hosting) for more details about how hosting was set up and the difficulties the team ran into. The application also uses **[Flask](http://flask.pocoo.org/)** as the Back End framework to use its routing system and template engine (at least in Phase 1, more to come later). **[SQLAlchemy](http://www.sqlalchemy.org/)** was also used to create models for the database that were built in phase 2. SQLAlchemy was initialized with the Flask app and the URL to the database. Local development had a locally stored database called ppdb (party people database). For production the database was hosted on AWS, with their Relational Database Service (RDS). This database is able to communicate with our elastic beanstalk environment which is hosting our site. 

##### Others
**[Apiary](https://apiary.io/)** was used in order to document the PartyPeople API so that other developers can obtain the data PartyPeople runs on. Apiary has a pretty simple UI and an in-site text editor that makes creating the documentation easier. **[Slack](https://slack.com/)** was used to communicate throughout the project. It was hooked up to the GitHub repository, so anytime something happened to the repository, whether someone pushed, commented on an issue, or created new tasks, the whole team would be notified via a bot post in a specific "GitHub" Slack channel. The team also had a "Scheduling" channel where team members posted what time they planned to work and where, so that the team could come together and create the application. **[yUML](http://yuml.me/)** was used to create simply UML diagrams online, to help the team visualize the interactions between the pillars and see the attributes of each pillar listed out. The team also adopted the **[ZenHub GitHub Extension](https://www.zenhub.com/)** which essentially transforms the GitHub UI into a more agile-oriented development process. ZenHub creates boards in GitHub and displays tasks as note cards on these boards. Team members can click and drag these tasks across boards to indicate where in the development cycle that task is. Our team mainly used the boards to categorize the tasks as "To-Do", "In Progress", "In Review", or as "Closed". There are more advanced features in ZenHub that our team has not yet explored, but we might discover them as progress on the application continues.

**[PlanIt Poker](http://www.planitpoker.com/)** was used to create user stories for the last phase. The team got together and created user stories based off the requirements. We talked through each requirement and wrote down a quick summary of what needed to be done. After we had all of our stories, we all logged into PlanIt Poker and voted on how much effort we thought each task would be. We chose to vote on effort as opposed to time, because one of the team members had done a similar process at a previous internship and they determined the effort of each story as opposed to how much time it would take. The voting started off by some team members describing what they thought the story would entail. Each team member then estimated how much effort each story might take. If there were large differences in the estimates, the person who thought the story would take the least effort would say why they thought it was easy, and then the person who thought the story would take a lot of effort explained their reasoning, and then the team voted again if they thought it was necessary.

The following are the stories the team created, with the estimated and actual efforts:
- Create a search API call
    - Estimated Effort: 3; Actual Effort: 3
- Create the search results page
    - Estimated Effort: 3; Actual Effort: 5
- Add a search bar to the header
    - Estimated Effort: 1; Actual Effort: 1
- Create a search query for the database
    - Estimated Effort: 5; Actual Effort: 3
- Create a presentation for the project as a whole
    - Estimated Effort: 2; Actual Effort: 3
- Create a critique of our website
    - Estimated Effort: 2; Actual Effort: 2
- Create a critique of another team's website
    - Estimated Effort: 3; Actual Effort: 2
- Create a visualization page of another team's API
    - Estimated Effort: 8; Actual Effort: TBA
- Update the wiki to reflect new updates to PartyPeople.me
    - Estimated Effort: 2; Actual Effort: 2
- Update Apiary to reflect changes to our API
    - Estimated Effort: 1; Actual Effort: 1

### Hosting
###### AWS Elastic Beanstalk Setup
We used AWS Elastic Beanstalk, a service for deploying and scaling web applications, to host our site. We elected to use this over Amazon’s other option, EC2, because Elastic Beanstalk automatically handles capacity provisioning, loading balancing, and auto-scaling. Additionally, we did not need the level of fine tuning possible with EC2.

To host our application, we began by creating an [AWS account](https://aws.amazon.com/). Once we had access to the AWS console we created an IAM user with the following permissions:

>* AmazonEC2FullAccess
* AWSElasticBeanstalkReadOnlyAccess
* AWSElasticBeanstalkEnhancedHealth
* AWSElasticBeanstalkWebTier
* AWSElasticBeanstalkFullAccess
* AWSElasticBeanstalkMulticontainerDocker
* AWSElasticBeanstalkService
* AWSElasticBeanstalkWorkTier

###### EB CLI Application Deployment
To create our Elastic Beanstalk environment and deploy our application we used a tool provided by Amazon, the Elastic Beanstalk Command Line Interface or [awsebcil](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html) for short. For an application to be deployed to the server, the source code must be zipped and stored in an S3 bucket that Elastic Beanstalk can access. Amazon’s command line tool provides an easy way to do this. The `eb deploy` command will zip the code, upload it to S3 and deploy the code on the the Elastic Beanstalk server. We referenced Amazon’s [AWS Elastic Beanstalk documentation](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/create-deploy-python-flask.html) to deploy our Flask application.

###### Custom Domain Names
After getting our website up and running, using AWS EB, we wanted our site to be accessible via a custom domain name, [partypeople.me](http://partypeople.me/). To accomplish this we used another AWS service, [Amazon Route 53](https://console.aws.amazon.com/route53/home) in conjunction with our Elastic Beanstalk instance. Route 53 allowed us to map the custom domain name, from [Namecheap](https://nc.me/), to the URL generated by Elastic Beanstalk. To do this we created a hosted zone. In that hosted zone we set up an ALIAS and a CNAME. The ALIAS points the URL generated by Elastic Beanstalk to an intermediate URL. The intermediate URL is then redirected to our actual domain, [partypeople.me](http://partypeople.me/), by the CNAME. After setting up hosted zone with an ALIAS and CNAME we copied the NS recorded, listed under Route 53, into the namespace records in our domain register, [Namecheap](https://nc.me/).

# Data Collection

For the first phase of the project, since only a few instances of each model were needed, team members manually collected data, either by using the API's listed below, or going to reputable sites like a candidate's personal website or a state's government website.

The second phase composed of a much greater momentum of data collection. The goal of the second phase was not only to make the pages dynamic, but to make the website insightful in some manner (more or less assembling lots of relevant information). In order to accomplish this task, a variety of steps needed to take place.

#### Locating Resourceful APIs
Of course, we can't just make up the data ourselves, so we have to look towards other publicly disclosed APIs that provide the data we need. While there are thousands of APIs out there, the APIs that really stick out are Google Civic API, GovTrackUs API, OpenFEC API, Huffington Post API, Mediawiki API, and Open States. Normally, it wouldn't be ideal to use so many APIs, but the fact of the matter is that the data we're looking for isn't condensed in a select few APIs. If you're interested in each of these APIs, please scroll below to see each API in more detail.


#### Send RESTful Requests to APIs
You would think that the best part of data collection is finding the data sources, but assembling and interpreting the received data brings out your true inner excitement (but not the giggling kind of excitement, this is serious work). Much like using power tools in construction, we often use "tools" in programming, in this case, Python libraries/modules. 

BeautifulSoup is perhaps one of our most widely Python module in our scraping programs. It has a profound nature of translating a URL request into a multi-depth, dictionary based Python object. This module equips the programmer to easily map which objects from the response to manipulate. The issue with using BeautifulSoup, however, is that BeautifulSoup is primarily for converting HTML into Python based objects (scraping website UIs). 

Which brings me to the more important libraries/modules...

For generating and sending a request, urlopen is the recommended Python module to use for RESTful requests. Because urlopen is primarily based on the REST, a core feature that urlopen provides is the manner in which it manages responses. We use urlopen to send requests to the API endpoints, and to receiving the response from the API endpoints. Most of our scraping programs are written to feed urlopen as an argument into a BeautifulSoup object so we can continue to manipulate the data in the response. Now the question is, does Python provide a module for manipulating JSON specific responses?

Yes, they do indeed. Well it turns out the json, the Python module, translates the JSON response into a multi-depth dictionary based Python object, much like BeautifulSoup (is that a coincidence?). We use json to read the data in the json object in order to filter, massage, and interpret the received data.

Oh, but wait. There's more! 

That's right, you can get a free fork with this purchase! Actually, forget the forks but let's not forget about the optimizations.

When there are thousands (tens of thousands for us) of generated requests, the program starts to run slow. This is when the threading Python module comes in handy. Threading is a powerful computer science paradigm thats been around for decades, but threading can have grave consequences. You have to be careful about when you read or write to files that multiple threads may have access to. If you can manage these accesses in sync, then the beauties of multithreading will show in your program's performance. 

How did we keep the threads synchronous? We only used the threads to send requests and write the responses to their own new files (after checking and massaging the data).

#### Filter Data in Response
Its really simple to filter the data if you have the right tools. In our case, Python and its modules are very handy tools in making our task easier. In this stage, we stored the relevant data that we wanted to keep, and threw away any other data. Essentially, any data that pertained to political candidates, states, state elections, and political parties (especially any metadata that linked each of these) we tried to save locally.

Several general attributes of interest:
- foreign key ids
- names
- critical meta data (such as location, etc.)

#### Massage Data
Finally, we have to "massage" (means to alter the data to your needs) the data to match the needs of the backend and frontend teams. This stage is important in ensuring that the data can be and is useful to these teams, else it is just a bunch of raw, senseless data. Also, this stage doesn't take place until we've collected and saved all the data from the listed data sources.

The steps we took in this stage:
- Update the files to ensure everything is in JSON format
- Map the saved data responses to each other
- Join the saved data responses
- Reorganize and massage the result of the join
- Forward final result to Backend (for database storage) and Frontend (for a json schema/example) teams.

For the second phase of the project, the following APIs were used to collect data to obtain many instances of each model.

### Google Civic API
The Google Civic API is a project started by Google several years ago to encourage and enhance political awareness in the United States local communities. This API provides several endpoints that return core details of local, state, and federal elections (based on address and election Id) as well as representative and voter information. The Google Civic API stands as the most important source of data scraping, and really, a foundation to our data.

Endpoints
* /voterinfo
* /representatives
* /elections

Contributions
* Elections (all) (name, date, type, location, candidates)
* Candidates (name, party, and elections)
* States (elections)
* Parties (affiliated politicians/candidates)

### Open States API
Interestingly enough, SunLight Labs provides a substantial amount of data in regards to the representatives in each state. The data returned not only includes detail descriptions of each state and federal representative (such as name, position, party affiliation, contact information, etc.), but this API also returns equivalent attributes for the local/community representatives. This enormous amount of data returned helps equip our developers in processing many of the key components that are missing from the Google Civic API.

Endpoints
* /legislators
* /districts

Contributions
* States (name, majority party affiliation, representatives)
* Candidates (name, position, party, contact info, bio)
* Parties (affiliated politicians/candidates, states controlled)

### MediaWiki API
Wikipedia has been and continues to exist as the largest and most widely used encyclopedia on the Internet. While the Encyclopædia Britannica is the more prestigious (and almost has a 250 year head start on Wikipedia) source, the collaborative work on the Wikipedia articles help place Wikipedia as a considerable competitor against the Encyclopædia Britannica.

The immense amount of work on Wikipedia includes a wide variety of articles that supply the basic state (capital, population, etc.) and political party (name, description, etc.) information we're looking for.

Endpoints
* /api.php

Contributions 
* States (name, capital, population, governor )
* Party (name, description, HQ address, leader)

### Open FEC API
The FEC (Federal Election Commission), an agency geared towards regulating the campaign finances and contributions, recently began a campaign on publishing their data through RESTful APIs. Their API discloses candidate and committee financial details, which are key to supporting the missing election candidate information from other APIs.

Endpoints
* /election-dates
* /candidates
* /candidates-search
* /candidates-total
* /candidate
* /names/candidates

Contributions
* Federal Elections information and date, Candidate information 
* Candidates (Date of birth)
* Elections (name, date, location, type)

### Huffington Post API
The Huffington Post is a large media organization that provides news media and pollster results, often over politics. Fortunately, the Huffington Post publicly discloses their news and pollster results through an API. A particular topic from the API that maintains our interest is the favorability ratings, which includes the poll numbers revealing the percentage of users that like or dislike a candidate. This will aid in distributing more complete candidate information.

Huffington Post API: 
Endpoints
* /polls

Contributions
* Candidates (poll numbers/favorability)

### GovTrack.Us API
GovTrack is an online entity that was the first to create open data on Congress's legislation and official records. This entity delivers a free to use API that gives information on the representatives in office (names, date of birth, etc.) and bills passed or currently being processed in Congress. Our intents lie more towards scraping data on the representatives in office, not so much the bills.

GovTrack Us API:
Endpoints
* /person

Contributions
* Candidates (names, summary, date of birth)

### Ballotpedia API
Much like the Wikipedia, Ballotpedia pursues to be an encyclopedia on United States politics and elections. The magnitude of election and candidate information that Ballotpedia discloses places Ballotpedia as a serious candidate for us in terms of data scraping. While their APIs are only available to select organizations, we may find uses for Ballotpedia to support the missing candidate, party, election, and state information that we're longing so much for.

Contributions
* Elections(type, state it's in, description, election date), 
* Candidates (names, summary, date of birth, party affiliation, previous offices held) 

### OpenSecrets API
A non-profit organization, Open Secrets is a product of the Center for Responsive Politics, which equips its audience with candidate financial information and biographies. Once again, another important candidate for sustaining candidate data in an accurate manner, but Open Secrets discloses direct concerns to API users on the republishing and commercial use of its data.

# PartyPeople API
PartyPeople uses these API's to create an API of our own, the documentation for it can be found on [Apiary](http://docs.partypeople.apiary.io/#). The PartyPeople API is used in our own site to allow for our front end to communicate with our back end. The API will turn the front-end's GET request into a database query, which is then executed on the database in AWS. The query's results are then sent back through the API back to the front-end where the webpages are then populated with the information returned. This API was built using [flask-restless] (
https://flask-restless.readthedocs.io/en/stable/quickstart.html) to create the routes for these GET calls. Each function structures the corresponding DB query using the provided parameters passed in path by the URL call to the API, and returns the result back as a JSON object. 

Optimizations

As we continued to develop our website, we noticed that a large portion of the page load time was occurring due to the database APIs. The APIs appeared to be returning the data after undergoing expensive operations to join all the tables. In pursuit of speeding up the load time, we decided to write several new API endpoints, each of which run their own python script to manually massage and join the tables. Taking advantage of python dictionaries (hash tables), the results revealed that the scripts manually joining the tables significantly reduced the load time (between 1 minute and 33 seconds to 1 second). Overall, the average page load time was only a few seconds at most, instead of several minutes from before these changes.

Depending on the number of rows being returned, the greater the return amount, the longer it would take to load. Fortunately, the python scripts consistently take the same amount of time to load, and they all load within a reasonable time frame. Of course, with pagination everything would be much quicker, but we decided to go with a eager cache (load all of the data at once since it wasn't going to take long anyway).

Former to Optimized:

 - /api/election to /api/elections
 - /api/candidate to /api/candidates
 - /api/party to /api/parties
 - /api/state to /api/states


# Search Capabilities
Search is a common feature in modern websites. Most websites provide a search feature, however, often times these websites do not provide the flexible searching algorithms that we provide. In our search results, we provide the option to see if the search finds any "and" or "or" results, as well as which model and attribute the search result is found. 

The difference between "and" and "or" is in regards to:

 - "and" : All of the words in the search must exist in be in the same order.
 - "or" : Only one of the words needs to exist, and the words can be in any order.

Through entering a search term in the search box in the header, you'll be brought to a search results page, where you can choose to display the "and" or "or" results. Below the and/or switch, you'll see 4 sections, each a title of a model and the search results of that particular model. 

##Search Implementation

We simply just created a API route that runs a python script over the search term. The script queries for all of the data of every model, iterates over each model's attribute, and searches each row of data for whether the search term exists (based on whether its a "or" or "and" search). The frontend then calls the API and displays the results.
