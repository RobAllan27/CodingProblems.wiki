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

Package - findIfNumbersInArraySumToTotal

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
* 	Part 2 - simply see if we cane make the totl out of N entries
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

