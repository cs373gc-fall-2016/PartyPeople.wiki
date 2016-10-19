![](https://d3ui957tjb5bqd.cloudfront.net/images/screenshots/products/59/597/597157/political_action-02-f.jpg?1438984799)
# Developer Guide
### Tools Used
###### Front End
The main tool used for Front End development in Phase 1 was **[Twitter Bootstrap](http://getbootstrap.com/)**. Bootstrap's **Carousel** functionality was used to create the home page, where the carousel displays images relating to each model and upon clicking them, the user is redirected to a table with all the instances of that model. The **DataTables** functionality was used to created the tables in the model pages, allowing for the table to be sortable in ascending or descending order by any column, as well as adding a search bar so the user can filter rows based on keywords. The **grid system** was also used throughout the application, allowing for web pages to be responsive and helping organize content.

###### Back End
The team chose to host the application using **[Amazon Web Services](https://aws.amazon.com/)** as it is more commonly used in industry. See the section below on [Hosting](https://github.com/cs373gc-fall-2016/PartyPeople/wiki/Developer's-Guide#hosting) for more details about how hosting was set up and the difficulties the team ran into. The application also uses **[Flask](http://flask.pocoo.org/)** as the Back End framework to use its routing system and template engine (at least in Phase 1, more to come later). **[SQLAlchemy](http://www.sqlalchemy.org/)** was also used to create models for the database that will be built in Phase 2.

###### Others
**[Apiary](https://apiary.io/)** was used in order to document the PartyPeople API so that other developers can obtain the data PartyPeople runs on. Apiary has a pretty simple UI and an in-site text editor that makes creating the documentation easier. **[Slack](https://slack.com/)** was used to communicate throughout the project. It was hooked up to the GitHub repository, so anytime something happened to the repository, whether someone pushed, commented on an issue, or created new tasks, the whole team would be notified via a bot post in a specific "GitHub" Slack channel. The team also had a "Scheduling" channel where team members posted what time they planned to work and where, so that the team could come together and create the application. **[yUML](http://yuml.me/)** was used to create simply UML diagrams online, to help the team visualize the interactions between the pillars and see the attributes of each pillar listed out. The team also adopted the **[ZenHub GitHub Extension](https://www.zenhub.com/)** which essentially transforms the GitHub UI into a more agile-oriented development process. ZenHub creates boards in GitHub and displays tasks as note cards on these boards. Team members can click and drag these tasks across boards to indicate where in the development cycle that task is. Our team mainly used the boards to categorize the tasks as "To-Do", "In Progress", "In Review", or as "Closed". There are more advanced features in ZenHub that our team has not yet explored, but we might discover them as progress on the application continues.

### Hosting
Explain **hosting** (how do you set up AWS server)

### Fork Us!
deets on how to fork this project and contribute. how to set up environment and whatnot 

# API's
explain what we used and why we chose them


# PartyPeople API
PartyPeople will be creating an API so developers can access our data and use it for their purposes. While the API has not yet been created (it will be after Phase 2), the documentation for it can be found on [Apiary](http://docs.partypeople.apiary.io/#).
