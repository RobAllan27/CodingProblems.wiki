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

Backup Calendar - see [here](https://github.com/RobAllan27/CodingProblems/wiki/Porblem-Backup-Calendar)

# Problem Given a string validate if it is well formed.

Given a string of round, curly, and square open and closing brackets, return whether the brackets are balanced (well-formed). For example, given the string "([])[]({})", you should return true. Given the string "([)]" or "((()", you should return false.

Validate Well Formed-ness Project - see[here](https://github.com/RobAllan27/CodingProblems/wiki/Problem-Well-Formed-String) 

# Project Run Length Encoder

Package - runLengthEncoder

## Problem Overview
This project carries out a run length encoding and shows a single character to show the number of  occurences of the following character.  - for example AAABBCCC is 3A2B3C.

Run Length Encoder Project  - see [here](https://github.com/RobAllan27/CodingProblems/wiki/Problem-Run-Length-Encoder)