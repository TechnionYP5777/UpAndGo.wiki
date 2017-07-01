This page will detail the coding standards of Up&Go project. Each member should restrict to them.

# Develop Languages, Environments & IDE
The Project created and developed by students (with guidance) as their final project.Such that, it comes with some strict restrictions:
* Use Java Language as your code base. Specific use the newest JDK from oracle site: JDK 8. <br>
* Spartanize your code. <br>
* Use the newest Eclipse for Java developers . It is important due to the code refactoring plugin you should install and use - Spartainzer.<br>
* Try to avoid from committing code with warning as much as you can (though, we allow warnings).<br>
* Don't commit commented-out code. <br>

# Documentation
Each class should include a documentation that contains the name of the Author and a small description of the class.<br>  
```
/**
 * 
 * @author: Karma Police
 * @since 25-08-97
 * 
 * Class for arresting the man who talks in maths .
 * 
 */
```

# Switching between program version
After releasing version 1.0 we've split the code in order to transer the project into a web-based platform.<br>
Version 1.0 is available by using the following git command:<br>
```
git checkout old_project
```
And in order to return to the latest code run the git command:<br>
```
git checkout master
```

# Misc.
* When working on the code, commit your code as much as can.