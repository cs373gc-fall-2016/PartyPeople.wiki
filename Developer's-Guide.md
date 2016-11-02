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
The team chose to host the application using **[Amazon Web Services](https://aws.amazon.com/)** as it is more commonly used in industry. See the section below on [Hosting](https://github.com/cs373gc-fall-2016/PartyPeople/wiki/Developer's-Guide#hosting) for more details about how hosting was set up and the difficulties the team ran into. The application also uses **[Flask](http://flask.pocoo.org/)** as the Back End framework to use its routing system and template engine (at least in Phase 1, more to come later). **[SQLAlchemy](http://www.sqlalchemy.org/)** was also used to create models for the database that will be built in Phase 2.

##### Others
**[Apiary](https://apiary.io/)** was used in order to document the PartyPeople API so that other developers can obtain the data PartyPeople runs on. Apiary has a pretty simple UI and an in-site text editor that makes creating the documentation easier. **[Slack](https://slack.com/)** was used to communicate throughout the project. It was hooked up to the GitHub repository, so anytime something happened to the repository, whether someone pushed, commented on an issue, or created new tasks, the whole team would be notified via a bot post in a specific "GitHub" Slack channel. The team also had a "Scheduling" channel where team members posted what time they planned to work and where, so that the team could come together and create the application. **[yUML](http://yuml.me/)** was used to create simply UML diagrams online, to help the team visualize the interactions between the pillars and see the attributes of each pillar listed out. The team also adopted the **[ZenHub GitHub Extension](https://www.zenhub.com/)** which essentially transforms the GitHub UI into a more agile-oriented development process. ZenHub creates boards in GitHub and displays tasks as note cards on these boards. Team members can click and drag these tasks across boards to indicate where in the development cycle that task is. Our team mainly used the boards to categorize the tasks as "To-Do", "In Progress", "In Review", or as "Closed". There are more advanced features in ZenHub that our team has not yet explored, but we might discover them as progress on the application continues.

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
PartyPeople will be creating an API so developers can access our data and use it for their purposes. While the API has not yet been created (it will be after Phase 2), the documentation for it can be found on [Apiary](http://docs.partypeople.apiary.io/#).
