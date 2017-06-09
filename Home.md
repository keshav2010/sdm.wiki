# SDM: Student Data Manager 
### SourceCode Overview
The Program is currently Divided into 4 packages 
		
1. _**data**_: this package consist of classes that represent the Data to be managed by the application 
1. _**displaywindow**_ : package that contain classes that are responsible for displaying content, setting up GUI 
1. _**mainclass**_ : Main class contains main method.
1. _**programflow**_ : Consists 2 classes that define 2 different path that program follows during execution

**Broad overview of program execution**

The programflow package contains two classes, NormalFlow and Configflow, these two classes represents the execution flow of the program, when the program is executing for the very first time on system, it is supposed to execute Configflow which will further execute Normalflow.
if in case program is not executing first time, it will proceed with Normalflow

