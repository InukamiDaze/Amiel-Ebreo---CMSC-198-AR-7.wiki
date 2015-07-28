**Week 1 (June 17 – June 19)**    
Before I was introduced to the Web Team’s task board at Trello, I was given the task of installing, configuring and studying Joomla and WordPress. Afterwards, my supervisor, Sir Ariel, gave me a screenshot of a webpage and instructed me to use WordPress and build a website exactly like the one in the screenshot using a theme he provided as basis. This task not only served as a refresher to HTML, CSS, and PHP but also a hands-on experience of how it works in WordPress.      
Each theme has a pre-built structure automatically positioning the basic components of a webpage such as the header, main navigation menu, and footer. However, it is still possible to reposition these components by editing the theme’s PHP files. Right then my task was to build and fix the abnormalities in the theme immediately after installing it.      
In building the sample website I mostly stuck to using the Text widget for the structure, custom.css for the design, and the theme’s PHP files to maintain the functionality of each component whenever changes were made.
I finished building the website on Friday, June 19.      
Hours completed this week: 27.36            
Accumulated hours completed: 27.36

**Week 2 (June 22 – June 26)**          
My next task was to make the website I built responsive in consideration of mobile devices. Screen sizes vary from smartphones to tablets but I was only given the task to make it responsive for devices with 320px maximum width. Sir Ariel introduced me to the @media query to be used in CSS in order to make a website responsive. Through the @media query specified CSS components can be override when a website is viewed at a specified maximum width. This is especially handy when it comes to customizing the appearance of a website in mobile devices.
I finished this task on Wednesday, June 24.          

I was then introduced to the task board after completing the website. In the task board, tasks are made by the Web Lead, Sir Ariel, and it’s up to us which task we will undertake. Tasks vary from updating content to adding new features to various websites depending on the clients’ responses and requests. Since the Web Team was already in the middle of a sprint when I was given access to the board, I wasn’t allowed to pick my own tasks yet. Instead, as an introduction, I was assigned simple tasks that gradually gave me the idea of how they work as a team, and the kind of work they were doing at that particular sprint.        
Once I got the hand on things I was allowed to pick my own tasks.      
For the remainder of the week I mainly worked on Solutions Resource’s own website, Clark Water Corporation, and the Filipino Chamber of Commerce in the Pacific Northwest, mainly focusing on the user interface.     
Hours completed this week: 43.84            
Accumulated hours completed: 71.2

**Week 3 (June 29 – July 3)**       
The bulk of this week involved transferring content for the Filipino American Herald website. In-between transferring content from a client-provided material I also took tasks that involved fixing the navigation menu and adding a feature to the sidebar of the same website.      
I also worked on a new website, the Pacific Sky and Travel Tours working on each page with a footer the same as the homepage. I used WordPress' page builder to readjust the contents. The Facebook like box was taken from the Facebook page of PST, I only modified the code for it to fit perfectly with the Google Maps box.
I encountered several issues this week the first being in the website of Clark Water Corporation involving the configuration of an image carousel. Since we were already working on a website uploaded to a server there is a limitation in accessing and editing the PHP files. From my understanding only the web lead has the option to access the files and make direct changes on them. Making even the smallest of errors is harmful to the website since there is a big chance of it breaking. So as much as possible we have to solve the issue with the options provided by WordPress. Sir Christian, one of the members of the web team, solved the problem after configuring the sizes of the images. The second issue was in the navigation menu of the Filipino American Herald. Again I was limited to the options provided by WordPress but even with the files available for editing in the dashboard tracing the code was difficult. I managed to fix the issue late in the morning the day I took the task.      
Hours completed this week: 43            
Accumulated hours completed: 114.2

**Week 4 (July 6 – July 10)**       
So far the websites that I took tasks from were already built and the main concern was maintaining them. This week new tasks for a completely new website, the National Book Development Board, were set up on the task board. This counts as my first real experience in building an actual website using WordPress for a client.
The first set of tasks was to transfer the contents of the old website to the new website. The new website already has a theme installed so transferring and viewing data would be easier. The idea behind starting with the content first was to give us an idea what the website would look like when changes to the design and features of the new website are made.     
I also took the task of fixing the layout of the projects’ page of the company’s website as well as making the header menu responsive after making minor modifications to it.      
On Thursday this week sir Ariel informed us of a new project that would be built from the ground up. The client didn’t have any new website not even a logo to start with so we have the complete artistic freedom of choosing our own designs. Though I didn’t have any experience when it comes to graphical design I managed to submit my own logo providing the client a variety of options.      
The interns were also given a task to be presented next week. The task was to study a lesson/concept from a field different from ours by approaching any of the employees in Solutions Resource except our own supervisor. It was up to us how we would present the lessons we learned.           
Hours completed this week: 40.83            
Accumulated hours completed: 155.03

**Week 5 (July 13 – July 16)**         
We were halfway done in transferring the contents of the old website to the new website by the start of this week. I had problems in managing some pages which had their own functionality that is not supported by the theme. Usually if we want to add features to a website we’d code it but our first option was to find a suitable Wordpress plugin and configure its code instead to save time. And even with the plugin properly working I still had to make sure that it fits with the theme being used by the new website. I wasn’t able to properly change configuration of the alphabetical listing plugin I used for the gallery page however I managed to make it work by first disregarding the structure of the theme making the position of the alphabetical listing menu awkward. Fixing this problem is first priority next week.     
I was also taught the importance of crosschecking a website currently in development through different internet browsers. There are some cases when a website is fixed in one browser but broken on the other. This was the case when I checked the website of the National Book Development Board using Mozilla Firefox. The problem was minor and I was able to fix it using Mozilla specific queries in the CSS.      
I listened to one of Sir Niko’s quick discussions about AJAX for my presentation on this week’s intern orientation. AJAX is an efficient way of handling database features on websites in that the webpage does not need to reload itself whenever contact to the database is made and information is either passed or retrieved. For my presentation I created a simple table with dummy data in PHPMyAdmin, a PHP file which connects to the database and retrieves data, and an HTML file which asks the user for a request by picking a name from a list. Once a name is chosen the webpage will immediately display the information associated with the name in the table.      
One limitation I found using AJAX was that it needs a primary key to display a specific result. Otherwise its function would be similar to a search filter.           
Hours completed this week: 33.42            
Accumulated hours completed: 188.45

**Week 6 (July 20 – July 24)**             
I continued the work I left from last week regarding the Award Winning Books page of the National Book Development Board. I made one post for each entry repeating the same lines of code to display each award winning entry visually the same but with their own specific content. I used WordPress' page builder to accomplish this task which took me until Thursday to finish. On Friday I searched for a WordPress plugin that would mimic the search filter feature of the old NBDB website. The closest plugin that I could find was the Search & Filter plugin but in order for it to work properly the posts must be wholly present on a page and not as separate posts. In the afternoon of Friday my supervisor game me the task of working on a custom page template he made that would work specifically for the theme. Through this custom page template each post will appear in the same format as displayed in the old NBDB website. The custom page template is a new PHP file initially the same as the single-post and many-post view of the theme we were using. The PHP files will echo data to the page depending on the view (whether single post or many posts). It is important to note the slug used to refer to the specific fields such as book title and author. If the slug is incorrect the data for that specific entry won't appear in the front-end view of the page. The custom fields were defined using the Types plugin. I worked together with sir Christian to finish this task later in the afternoon.

Three of our fellow interns spent their last day of their internship today. As a treat for the company all of us interns chipped in for the afternoon snack time. This day is also my second to the last day before completing my internship in Solutions Resource.               
Hours completed this week: 43.56            
Accumulated hours completed: 232.01

**Week 7 (July 27)**        
Together with sir Christian and sir Ariel we continued the task I left off last week which was to transfer the contents award winning books of NBDB to the new website we were building. This time we used the custom page template we made last Friday. Since it was my last day I wasn't able to complete the whole task covering only letters Z to the first page of letter S of the 600+ award winning books listed.      
I was given a certificate of completion before I properly ended my internship at Solutions Resource completing a total of 240 hours.      
Hours completed on Monday: 8.00       
Accumulated hours completed: 240.01

