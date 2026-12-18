# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"
<img width="545" height="112" alt="image" src="https://github.com/user-attachments/assets/ebbeec3f-ad84-437b-9802-3c9320182f5a" />

## COMMAND AND OUTPUT

Remove the directory "my-folder"
<img width="552" height="107" alt="image" src="https://github.com/user-attachments/assets/563f976f-3bfd-4952-9dfa-f9c9aa517c35" />

## COMMAND AND OUTPUT
<img width="611" height="130" alt="image" src="https://github.com/user-attachments/assets/f0a73f47-8093-437b-90d0-db65df98546c" />


Create the file Rose.txt

## COMMAND AND OUTPUT


Create the file hello.txt using echo and redirection
<img width="626" height="132" alt="image" src="https://github.com/user-attachments/assets/caf05767-ec68-4476-aa75-27130deefbe5" />

## COMMAND AND OUTPUT

Copy the file hello.txt into the file hello1.txt
<img width="517" height="80" alt="image" src="https://github.com/user-attachments/assets/78b8379b-c83d-4231-9556-29d11f497627" />

## COMMAND AND OUTPUT

Remove the file hello1.txt
<img width="425" height="77" alt="image" src="https://github.com/user-attachments/assets/610ee9bd-e3d5-494b-89d4-6577a00047cf" />

## COMMAND AND OUTPUT

List out the file hello1.txt in the current directory
<img width="527" height="135" alt="image" src="https://github.com/user-attachments/assets/585b9e13-c4eb-4d89-b160-12859530a1b8" />

## COMMAND AND OUTPUT

List out all the associated file extensions 
<img width="760" height="857" alt="image" src="https://github.com/user-attachments/assets/9c0ab45b-c31a-41b6-af0f-1baa69ce56d3" />

## COMMAND AND OUTPUT


Compare the file hello.txt and rose.txt
<img width="567" height="242" alt="image" src="https://github.com/user-attachments/assets/ab5511cf-2259-4287-938d-44a14a089f99" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
@echo off
set name=John
echo Hello, %name%!
pause




## OUTPUT

<img width="437" height="152" alt="image" src="https://github.com/user-attachments/assets/ca8d3f70-54b7-4d5e-a9a7-e6ff8ea7a290" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.

@echo off
:main
set /p number=Enter a number: 
rem Calculate remainder when divided by 2
set /a remainder=%number% %% 2
if %remainder%==1 (
    echo %number% is an odd number.
) else (
    echo %number% is not an odd number.
)

:choice
set /p continue=Do you want to check another number? (Y/N): 
if /i "%continue%"=="Y" goto main
if /i "%continue%"=="N" goto end
echo Invalid choice, please enter Y or N.
goto choice
:end
echo Thank you for using the odd number checker!
pause

## OUTPUT
<img width="677" height="252" alt="image" src="https://github.com/user-attachments/assets/b7224128-7620-4bc2-b29b-731ec271ca1f" />


Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.


@echo off
for %%i in (1 2 3 4 5) do (
    echo Number: %%i
)
pause

## OUTPUT
<img width="460" height="217" alt="image" src="https://github.com/user-attachments/assets/d99b5055-9ef0-439d-ba1f-94196b3a1668" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
@echo off
if exist sample.txt (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)
pause
## OUTPUT
<img width="616" height="260" alt="image" src="https://github.com/user-attachments/assets/2f133e84-0e6a-48fc-90e4-11a302df56bc" />



Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
@echo off
:menu
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
set /p choice=Choose an option: 
if "%choice%"=="1" goto hello
if "%choice%"=="2" goto createfile
if "%choice%"=="3" goto end

:hello
echo Hello, World!
goto menu

:createfile
echo Creating a file...
echo This is a new file > newfile.txt
goto menu
:end
echo Goodbye!
pause

## OUTPUT
<img width="642" height="430" alt="image" src="https://github.com/user-attachments/assets/36962fef-e46d-4ed9-8048-eadb29cff3f3" />



# RESULT:
The commands/batch files are executed successfully.

