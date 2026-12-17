Student Task Manager 

Technology stack for developing ANY FULLSTUCK APPLICATION 

For Frontend --> HTML, CSS and JavaScript 
For Backend --> Node.js and Express 
For Database -- Sqlite with better - Sqlite2 
for password Security -- bcryptsjs 
for Login Session --> express-session 

.env --> Manage configuration and CORS to allow out front and backend communication running on diffrent port 

Project structure --> 
frontntend files --> inside public folder 
Frontend files 
    - index.html ( login interface/registration structure)
    - dashboard.html --> for task manager 
    - style.css --> Styling the html 
    - auth.js --> for front end related authentication 
    - Dashboard.js --> task-releated frontend code. 

Project root: 
    - db.js -- > database setup 
    - Server.js --> backend server APIs 

.env --> main environment configuration detail 
.env.example --> clone of .env file, this is the file to push on github 
.gitignore --> we put everything that we don't want to push to git 

README.md --> document out project requirments,implementation  folder structure, technologies setup and development 


git and Github 


--------------------------------------

QUICK REVISION : 

HTML --> Creates structure <Link rel='stylesheet' href-'style.css'> 
CSS --> Controls the design and apperance  <script src = 'auth.js'></script> 

Javascript and events 
const button = document.getElementById('add')
button.addEventListner('click', function()){
    console.log("Button is clicked) // here we fetch the actual API
    fet('post API')
}

Node.js, Express and APIs 

-- Node.js: is a runtime environment allows JS to run outside the browser 
-- express Express is a Node.js framework --> to create the backend server and and APIs 
-- API allows 2 S/W components to communicate through req and res
    API methonds 
    - GET : rEAD/rETRIVE 
    - POST : cREATE
    - PUT : UPDATE 
    - DELETE delete

put /api/task/:id , the :id is a route parameter 
    eg. /api/task/5 --> refers to task id 5 

SQL Revesion 
tbl students 
---------------------------------
id      name    course  marks 
1       alis    Python  85
2       Bob     java    75
3       Sam     Python  90
---------------------------------

select * from students 

select * from students
where course = 'python 

select * from student 
where course = 'python' and marks>=85

slect * from Students order by marks DESC

How many student in my table 
    select count(*) from students ; 

=============
-------------
tbl students 
-------------
id      name     COURSE
1       alis  
2       Bob     
3       Sam     
--------------

---------------------------------
course 
---------------------------------
student_id      course 
1               Python
2               Java
3               sql
---------------------------------

INNER JOIN: is for the matching data

select student.name , Courses.course 
from student inner join Courses on student.id = Courses.student_id;

OUTPUT  

Alice    Python 
Bob      Java


LEFT JOIN 
select student.name , Courses.course 
from student LEFT join Courses on student.id = Courses.student_id;


RIGHT JOIN
select student.name , Courses.course 
from student RIGHT join Courses on student.id = Courses.student_id;


FULL OUTER JOIN 


-------------
table practice 

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    amount DECIMAL(10,2),
    status VARCHAR(30),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

INSERT INTO customers (customer_id, customer_name, city) VALUES
(101, 'Alice', 'Doha'),
(102, 'Bob', 'Dubai'),
(103, 'Charlie', 'London'),
(104, 'David', 'Qatar');

INSERT INTO orders (order_id, customer_id, amount, status) VALUES
(1001, 101, 500.00, 'DELIVERED'),
(1002, 101, 300.00, 'PENDING'),
(1003, 102, 700.00, 'DELIVERED'),
(1004, 103, 200.00, 'CANCELLED'),
(1005, 103, 300.00, 'PENDING');


GIT and GITHUB 
==============

git init --> Initialise local repo 
git status --> Checks the changes/modified or untracked files 
git add . --> stage changes 
git commit --> save a checkpoint/snapshot 

git push --> upload the commit to remote repo 
git pull --> Retrive and integrated remote changes 

git clone --> copy an existing repo

Branch --> Separate the line of developments 
pull request -- request a review an



