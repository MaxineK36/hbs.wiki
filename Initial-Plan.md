- Create a shell that allows the user to type simple commands to make a simple web page
- Skips all the shittiness of manual coding 

You should be able to:
* Set up a new project (new folder), initalized with an index.html file
* Be able to add files to a given project
* Be able to add aspects to a given file once inside a given project

Shell commands:
* create project [*project-name]
* * creates a new folder called project-name
* * creates a file inside called "index.html"
* * enters project-name (add /project-name/ to the file path)
* * * note: this calls the function enter_project
* * sets current file to index.html
* * * note: this calls the function enter_file
* [project] create file [*file-name]
* * creates a file <file-name> inside the current project
* * if a project is specified, enter the project, perform the action, then exit the project
* * * **generically, calling [project] at the beginning wraps the action with entering and exiting a project**
* enter project [*project-name]
* * add /project-name/ to the file path
* enter file [*file-name]
* * sets current working file to file-name
* [filename] add aspect [*aspect-name] [aspect-details]
* * appends HTML formatted text to the end of the current file, or file-name
* exit file
* * set filename to NULL
* exit project
* * cd ..
* quit
* * exits shell
* help
* * displays a list of options




