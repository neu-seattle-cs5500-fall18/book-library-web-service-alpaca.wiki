# Table of Contents
 <a href="#task"> Big Tasks</a>  
 <a href ="#technology"> Technologies</a>  
 <a href="#arch"> Architecture</a>  
 <a href="#area"> Ambiguous Areas</a>    
 <a href="#question"> Open Questions</a>   

# <a id ="task"> Big Tasks </a>
We need to design, develop and deploy a book catalog system. With this book catalog system, users can

+ add/search/delete/update book data through a convenient UI.
+ perform advanced search on their own book data, which can be filtered by a single book attribute or even compound attributes.
+ create individual book lists.
+ manage the book loan.

Finally, a web-based system will be available online so that users can interact with the system through the web UI.

In order to finish this task, we are planning to implement

+ **RESTful APIs**
+ **Web UI**
+ **Database storage**

# <a id ="technology"> Technologies</a>
In order to reach our goals, we are planning to use the following technologies:

+ ```Python 3.6.x```
+ ```Flask```
+ ```PostgreSQL```
+ ```Redis```

# <a id ="arch">Architecture </a>  
![](https://github.com/songzhe007/Song-zhe-webdev/blob/master/2018921162941327.png?raw=true)

# <a id ="area">Ambiguous Areas </a>  
**[Scalability]**  
What are the maximum throughput of user's requests per second?  
**[Latency]**  
Is there any latency requirement for each query?  

# <a id ="question"> Open Questions </a>
1. What would you expect to happen when you visit our website ?