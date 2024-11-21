## **Setup Requirements:**
### Required Programs:
- Microsoft Visual Studio Code (VsCode)
- VsCode Extension Pack for Java from Microsoft
- JDK (Ensure path enviroment variables for JAVA_HOME)

## **How to Run:**
1. Install the required programs.
2. Download a copy of the source code from the [repository](https://github.com/COMP3607-Team-16-Group-Project/Team-16-Project-Repository.git "GitHub Link to Team 16 Project Repository").
3. Open your copy of the project in VsCode.
4. Navitgate to comp3607_team_16_group_project -> input. Place a zipped copy of the COMP2603 Assignment 1 you would like to evaluate into this folder.
5. Navitgate to comp3607_team_16_group_project -> src -> main -> java -> com -> example -> App.java
6. Change line 44 to match the name of the file you would like to evaluate. For example, this:
```
File assignmentFile = new File("input\\Jane_Doe_816036030_A1.zip");//Define directory for input file.
```
could change to this:
```
File assignmentFile = new File("input\\John_Doe_816024202_A1.zip");//Define directory for input file.
```
7. Run Java.
8. The terminal should display the results of the program's evaluation of the assignment.
9. Navitgate to comp3607_team_16_group_project -> output. To find PDF files of any assignments you have used the program to evaluate.