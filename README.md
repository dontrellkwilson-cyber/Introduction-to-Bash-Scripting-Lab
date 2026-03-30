<h1>Introduction to Bash Scripting</h1>

<h2>Description:</h2>
Bash is a Unix shell and command language. It is a free software replacement for the Bourne Again Shell. It is used as the default login shell for most Linux distributions.
<br />


<h2>Languages and Technologies Used:</h2>

- <b>Bash</b> 
  

<h2>Environments Used:</h2>

- <b>Kali Linux</b>
  


<h2>Lab Walk-Through:</h2>

**Task 1**:

<p align="center">
Creating Your First Bash Script: <br />


<p align="center">
 <img width="550" height="550" alt="Image" src="https://github.com/user-attachments/assets/6c5c5cb1-5d10-459c-8ad7-6c7f42c1fd7c" />
 <br><br>
<img width="550" height="550" alt="Image" src="https://github.com/user-attachments/assets/032124a5-19e0-41bd-b6b0-695ecd6a0c31" />

 
**` Tasks Completed `**
- Open a terminal in Kali Linux.
- Create a new script: **` nano sample01.sh `**
- **Add the following code**:
   - #!/bin/bash
   - echo "Hello!"
   - pwd
   - id
- Save this file and exit.
   - **Save**: CTRL + O
   - **Exit**: CTRL + X
- Make the script executable: **`chmod + x sample01.sh `**
- Run the script: **`./sample01.sh`**
- Observe the output of each command in the terminal.

**` Overview `**
- This task introduces basic Bash scripting. It shows how to create a simple script, use the Bash interpreter, and execute commands from a file in Kali Linux.

  
  **Task 2**:
 <p align="center">
Bash Variables: <br/>

<p align="center">
 <img width="550" height="550" alt="Image" src="https://github.com/user-attachments/assets/3e79d2c8-052d-45bb-bf83-6f7df65ebb52" /> 
  <br><br>
<img width="550" height="550" alt="image" src="https://github.com/user-attachments/assets/ec313495-5c95-43d6-b7fa-3115d7d568f7" />

 <br><br>
</p>

**` Tasks Completed `**
- Open a terminal in Kali Linux.
- Create a new script: **`nano sample02.sh`**
- **` Add the following code: `**
  - #!/bin/bash
  - name="John"
  - lastname="Smith"
  - echo $name,$lastname
- Save and exit the file.
  - **Save**: CTRL + O
  - **Exit**: CTRL + X
- Make the script executable: **` chmod + x sample02.sh `**
- Run the script: **`./sample02.sh `**
- Observe the output displayed in the terminal.
  
**` Overview `** 
-  This task introduces variables in Bash and shows how they store and display data. It demonstrates assigning values to variables and using them in a script with the echo command.

  
 **Task 3**:
<p align="center">
Bash Debugging:  <br/>


 <img width="500" height="500" alt="Image" src="https://github.com/user-attachments/assets/a0329d7f-c2ab-4593-94da-aa4d229450d0" />
 <br><br>
<img width="500" height="500" alt="Image" src="https://github.com/user-attachments/assets/acd41e78-ae72-438a-b4c0-61b80efd747d" />
 
 **` Tasks Completed `**
 - Open a terminal in Kali Linux.
 - Create a new script: **`nano sample03.sh`**
 - **` Add the following code: `**
  - #!/bin/bash
  - name="John"
  - set -x
  - echo $name
  - set +x
- Save and exit the file.
  - **Save**: CTRL + O
  - **Exit**: CTRL + X
- Make the script executable: **` chmod +x sample03.sh `**
- Run the script: **`./sample03.sh `**
- Observe the output and note how each command is displayed as it executes.
  
**` Overview `** 
-  A Bash script was created and executed with debugging enabled, demonstrating how to trace commands and identify errors during execution.

  
  

<!--
 ```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```
--!>
