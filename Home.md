Welcome to Rob's Coding Problems wiki!

Projects tend to come with a set of test cases embedded and I have also added in some information.

# Project Find Next Missing Integer In Array

Package - findNextMissingIntegerInArray

## Problem Overview
This package aims to solve the following problem
 
 * Given an array of integers, find the first missing positive integer in linear time and constant space. 
 * In other words, find the lowest positive integer that does not exist in the array. 
 * The array can contain duplicates and negative numbers as well.
	
Interpreted this as
 *  if there is array with positives in it, then find next lowest missing inter that is greater than lowest positive.
 *  if the existing array positive starts at N, and there are no missing integers, then return one moe thnthe greatest number
 *  if there is only 1 positive then return 1 greater
 *  if there are no positive numbers (> 0) then return 0.

## Solution approach
 *  Put the numbers into a Set, and then sort the set - use a Treeset - gets rid of duplicates.
 *  Then use a stream and get get a set that only has positive values - here I treat 0 as not being positive 
 *  Then check to see if it is contiguous based on size and considering highest and lowset entries - 
 *  If contiguous, then return the next value up.
 *  If not contiguous, start at the beginning and calculate the next value up - if if is not just a single value up, return the missing value. 

#  Project Find If Numbers In Array Sum To Total

# Package - findIfNumbersInArraySumToTotal

## Problem
This package aims to deal with the following problem
 
Given a set of numbers, can we see if for any two numbers in the list, if added they will match a total. Given a list of numbers and target number T, return true or false whether any two numbers from the list add up to T.
* So as an example, given [9, 14, 5, 7] and T = 16, return true since 9 + 7 is 16.
* Further, how can we optimise this into one pass?
* Further, rather than just 2 numbers, return true or false if there are N numbers. So if N was 3 in the above, and T was 21 then return true as  9 + 5 + 7 = 21.
* One can assume that N will be smaller that the size of the list.
* Test cases are included in the package.  

## Solution - Strategy overview
* 	Part 1 - simply see if we can make the total out of 2 entries
* 	Part 2 - simply see if we can make the total out of N entries
*
### Strategy for part 1 - simply see if we can make the total out of 2 entries

*   Create an set of Integers  -  as an array list because we want to delete
*   We will iterate through the set of integers 
*   take the found integer value from the target total - leaves 'remainder'
*   See if the remainder exists in the set of Integers - if so we return true
*   if not we get rid of the first value form the array list and work on the shorter array list.
*   Stop when the array list only has 1 entry left and return false..


### Strategy for part 2 - simply see if we can make the total out of N entries

*   get the String into a Arraylist ofIntegers
*   then we work out a list of all the positions in the array - like 0,1,2, ... n 
*   then we fill the combinations of those position.
*   then we take each of those combinations and see if for any of them we get the target.
*   if any match we return positive

# Project Backup Calendar with Increasing Disk Storage
This project looks to create a backup calendar for a year. The program takes as an input 
*	N disk drives
*	A calendar Date
*	and a radix – to say how often a disk cyle should run.
Rather than simply rotating this disks, where a different ones is sued in strict rotation, and they are cycled, this allows some disks to hold progressively older data. If N were 7 and there was simple roarion policy then
*	Disk1 on monday
*	Disk2 on Tuesday etc
The business rationale for this is that if a data corruption issue is only found after a period of time, we have a disk to revert back to.
We only take one backup a day though 

Thus if the radix is 2 (i.e. binary, then the first disk will be used) and we have 3 disks
*	Day 1 – Disk 1
*	Day 2 -  Disk 2
*	Day 3 – Disk 1
*	Day 4 -  Disk 3
*	Day 5 – Disk 1
*	Day 6 - Disk 2
*	Day 7 - Disk 1
*	Day 8 - Disk 3
If the radix is 3, then disk 1 is used twice, then disk 2, then twice more for disk 1, then disk 2, then twice more disk A, then disk 3.
Allow for cases where the user mis-calculates how many disk he need -  he should have a set of n tapes (or other media) will allow backups for 2n−1 days. If he did not give you enough disks, then return the first disk. – ie he should have 10 disks for the year ina  binary system for example.

## Algorithm
*	This is based on the Towers of Hanoi problem.
*	Translate a date into a day of year - as a number.
*	Translate it into a number expressed to radix (e.g. if radux is 2 it is binary number).
*	Then work from the least significant character, and find the position of the first non zero value
*	If the first non zero position is say Y and Y is greater than the supplied number of disk, then a as fall back we will simply use the first disk.

For example - if we have a radix of 2 and x represents the day of year
*	x is 1 to bits 1 - first non zero is 4th character (from the right) - use 1st disk. 
*	x is 2 to bits 10 - first non zero is 4th character (from the right) – use 2nd disk.
*	x is 3 to bits 11- first non zero is 4th character (from the right) - use 1st disk.
*	x is 27 to bits 11011- first non zero is 4th character (from the right) - use 4th disk.
*	x is 28 to bits 11100- first non zero is 4th character (from the right) - use 4th disk.
Further if we have a radix of 3, then for the 27th and 28th day in base 3
*	x is 27 translated to radix(3) 1000 - first non zero is 4th character (from the right) - use 4th disk.

*	x is 28 translated to radix(3) 1001   - fist non zero character is the 1st character (from the right) -  use the 1st disk 

## Test Cases
The following test cases are provided 
radix 2 i.e. 2 day base cycle ###############
Should have 9 test disks
Check if only 8 disks at day 256 that we use disk 1 
•	x is 1 to bits 1
•	x is 2 to bits 10
•	x is 27 to bits 11011
•	x is 28 to bits 11100
•	x is 256 to bits 100000000
•	x is 257 to bits 100000001
•	x is 364 to bits 101101100
•	x is 365 to bits 101101101

getDiskChoiceForDate(int numberOfDisks, int radix, String dateInQuestion) - -eg.g 9,2,”01-Jan-2018”

radix 3 i.e. 3 day base cycle ###############
Should have 6 test disks

Check if only 3 disks at day 27 that we use disk 1 
•	x is 1 to bits 1
•	x is 2 to bits 2
•	x is 27 to bits 1000
•	x is 28 to bits 1001
•	x is 364 to bits 111111
•	x is 365 to bits 111112

radix 4 i.e. 4 day base cycle ###############
Should have 5 test disks
Check if only 3 disks at day 27 that we use disk 1 
•	x is 1 to bits 1
•	x is 2 to bits 2
•	x is 3 to bits 3
•	x is 27 to bits 123


•	x is 28 to bits 130
•	x is 256 to bits 10000
•	x is 364 to bits 11230
•	x is 365 to bits 11231

### Detailed Test cases -  method along with the expected results
getDiskChoiceForDate(9,2,"01-Jan-2018"),1);
getDiskChoiceForDate((9,2,"02-Jan-2018"),2);
getDiskChoiceForDate((9,2,"27-Jan-2018"),1);
getDiskChoiceForDate((9,2,"28-Jan-2018"),3);
getDiskChoiceForDate((9,2,"13-Sep-2018"),9);
getDiskChoiceForDate((8,2,"13-Sep-2018"),1);
getDiskChoiceForDate((10,2,"13-Sep-2018"),9);
getDiskChoiceForDate((9,2,"30-Dec-2018"),1);
getDiskChoiceForDate((9,2,"31-Dec-2018"),3);
getDiskChoiceForDate(6,3,"01-Jan-2018"),1);
getDiskChoiceForDate((6,3,"02-Jan-2018"),1);
getDiskChoiceForDate((6,3,"27-Jan-2018"),4);
getDiskChoiceForDate((3,3,"27-Jan-2018"),1);
getDiskChoiceForDate((6,3,"28-Jan-2018"),1);
getDiskChoiceForDate((6,3,"20-Nov-2018"),5);
getDiskChoiceForDate((6,3,"30-Dec-2018"),1);
getDiskChoiceForDate((6,3,"31-Dec-2018"),1);
getDiskChoiceForDate(5,4,"01-Jan-2018"),1);
getDiskChoiceForDate((5,4,"02-Jan-2018"),1);
getDiskChoiceForDate((5,4,"27-Jan-2018"),1);
getDiskChoiceForDate((5,4,"28-Jan-2018"),2);
getDiskChoiceForDate((5,4,"13-Sep-2018"),5);
getDiskChoiceForDate((4,4,"13-Sep-2018"),1);
getDiskChoiceForDate((5,4,"30-Dec-2018"),2);
getDiskChoiceForDate((5,4,"31-Dec-2018"),1);

# Problem Given a string validate if it is well formed.

Given a string of round, curly, and square open and closing brackets, return whether the brackets are balanced (well-formed). For example, given the string "([])[]({})", you should return true. Given the string "([)]" or "((()", you should return false.

## Package wellFormedString
A basic runner for debug.
A class to hold the the tags that were created
A class that iterates through the string, makes decisions and stores values.

Uses a LinkedList and appends the last value - if a closing bracket is found then it sees if the last elemtns inthe LinkedList can be removed.
This has test cases additonally -  17 test cases - pretty thorough.

# Project Run Length Encoder

Package - runLengthEncoder

## Problem Overview
This class (RunLengthEncoder) implements a run length encoder. It takes a string and then iterates through the string. At the first character, it stashes it.
Then at each of the next character it either sees it is new character - in which case it appends a counters and 
the character.
 
At the end of the string we have to write out resutls (for the last character type and count) - we do all the other in the loop.
  
 The problem calls find simple counters
 *  Other problems may be if one allows numerics in the input character string and you have more than 9,
 *  how to differentiate between counters and characters. This could be solved with delimiters - say reserve '_' underscore

 A private boolean allows the delimiter to be run - test cases are currently without the delimiter.