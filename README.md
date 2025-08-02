Download Link: https://assignmentchef.com/product/SOLVED-Csci-2540-assignment-1

<p>1. (20 pts) Create a new Java class inside your package. The name of the class should<br/>
be ColorFinder.<br/>
(Note that the name of your file should be ColorFinder.java)<br/>
In color theory, the primary colors of an additive color system are red, green, and blue. An<br/>
example of a computer device which uses the additive color system would be your computer<br/>
monitor, because it adds red, green, and blue light together to make all of the colors you see<br/>
on your screen.<br/>
The primary colors of a subtractive color system are magenta, yellow, and cyan. An example<br/>
of a computer device which uses the subtractive color system would be your printer, because<br/>
it mixes magenta, yellow, and cyan colored inks together to make all of the colors you see on<br/>
paper.<br/>
Write a program that gets a string from the keyboard and tests whether the string contains<br/>
one of the primary colors.<br/>
Your program should be able to find the primary colors, no matter what letters in the color<br/>
are capitalized. For example, your program should be able to finds words like grEeN.<br/>
Begin by asking the user to type in a sentence. Once you have the sentence, you should<br/>
proceed to test it to see if it contains one of the primary colors.<br/>
If one of the additive colors is found in the sentence, print the message “Additive primary<br/>
color found.” to the screen.<br/>
If one of the subtractive colors is found in the sentence, print the message “Subtractive<br/>
primary color found.” to the screen.<br/>
Preference should be given to the additive colors, so that if a sentence contains both additive<br/>
and subtractive colors, you should ONLY print the message “Additive primary color<br/>
found.” to the screen.<br/>
If none of the colors are found in the sentence, print the message “No primary colors<br/>
found.” to the screen.<br/>
The following is an example of what you MIGHT see on the screen when your program<br/>
runs. The exact output depends on the values that the user types in while the program runs.<br/>
The user’s inputted values are shown below in italics:<br/>
Enter a sentence:<br/>
Roses are red, violets are blue.<br/>
Additive primary color found.<br/>
Here is another example run:<br/>
Enter a sentence:<br/>
Aqua is a color that is similar to Cyan.<br/>
Subtractive primary color found.<br/>
Here is another example run:<br/>
Enter a sentence:<br/>
Have you been to Yellowstone Park?<br/>
Subtractive primary color found.<br/>
Here is another example run:<br/>
Enter a sentence:<br/>
Yellow is next to green in the rainbow.<br/>
Additive primary color found.<br/>
Here is another example run:<br/>
Enter a sentence:<br/>
Black is technically not a color.<br/>
No primary colors found.<br/>
2. (20 pts) Create a new JAVA class in your package. The name of your new JAVA class<br/>
should be NumberGame.<br/>
Write a Java program that plays a number guessing game with the user.<br/>
Your program should begin by choosing a random number between 0 and 99 (inclusive).<br/>
This can be done with the following statements:<br/>
int secret;<br/>
Random generator = new Random();<br/>
secret = generator.nextInt(100);<br/>
After executing these statements, the variable secret will be holding a randomly generated<br/>
number from 0 to 99. If you need to get another randomly generated number, you just simply<br/>
repeat the last line again.<br/>
Next, your program should ask the user to try to guess what number was chosen.<br/>
If the user does not guess the number correctly, you should tell the user that the secret<br/>
number is higher or lower than the one they guessed. At this point you should allow them to<br/>
guess again.<br/>
Repeat this process until the user guesses the number correctly.<br/>
Whenever the user does correctly guess the number, you should stop the program and print to<br/>
the screen the number of tries that it took the user to guess the number.<br/>
Hint for Testing Your Program:<br/>
While testing your program, you can simply set secret to a known value, so that you can<br/>
properly test your program by knowing the correct answer.<br/>
For example:<br/>
int secret;<br/>
Random generator = new Random();<br/>
secret = generator.nextInt(100);<br/>
secret = 54;<br/>
Once you know the program works correctly, you need to take the “secret = 54;” line out so<br/>
the answer will be random each time the program executes.<br/>
3. (20 pts) Create a new JAVA class for this assignment. The name of your new JAVA class<br/>
should be CountFamilies.<br/>
Write a program that counts the number of families whose income is below a certain level.<br/>
Begin your program by asking the user to enter the number of families. Store this value in a<br/>
variable called numOfFamilies.<br/>
Next, create an array of size numOfFamilies. Then you will read numOfFamilies values<br/>
representing family incomes from the keyboard and place them into the array.<br/>
Next, find the maximum income of all the values entered, and print this value to the screen.<br/>
Finally, count the families that make less than 10% of the maximum income. Display the<br/>
income of each of these families, then display the count.<br/>
For example:<br/>
Please enter the number of families: 5<br/>
Enter an income: 8500<br/>
Enter an income: 109000<br/>
Enter an income: 49000<br/>
Enter an income: 9000<br/>
Enter an income: 67000<br/>
The maximum income is: 109000<br/>
The incomes of families making less than 10% of the maximum are:<br/>
8500<br/>
9000<br/>
for a total of 2 families<br/>
**************************************************************************<br/>
Technical Notes<br/>
• At the top of EVERY Java file you create, you must include a comment which states your<br/>
name. Include other commends in your programs as needed.<br/>
• Programs that do not compile will receive an automatic grade of “F”.<br/>
Submission instructions:<br/>
You need to submit your programs electronically on Canvas.<br/>
Please use a named package for each of your assignment. For example, for assignment 1,<br/>
create a new package and name your package as assg1_yourPirateId (use lower case for<br/>
your pirate id), such as assg1_smithj20. You also need to include a statement such as<br/>
“package assg1_smithj20;” at the beginning of each of your .java file (it will be<br/>
automatically generated in Eclipse if you create the class inside the given package). Please<br/>
follow this naming convention exactly for all future assignments. You will be deducted<br/>
points for not doing so.<br/>
When you submit your files to Canvas, please submit a zip file with your package folder<br/>
inside the zip file. The package folder should include only .java files (make sure you<br/>
include .java files, not .class files). The name of the folder should match with your package<br/>
name. (You can use 7-zip software to zip files/folder). Once your zip file is unzipped, it will<br/>
generate a folder that matches your package name.<br/>
A file called “Instruction on submitting an assignment” is also posted on Canvas (under<br/>
“Getting Started” module).<br/>
***************************************************************************</p>

Contact Email: Contact@assignmentchef.com