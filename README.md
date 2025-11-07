# Palindrome-Number
class Solution(object):     def isPalindrome(self, x):         # Negative numbers are not palindromes         if x &lt; 0:             return False                  # Convert integer to string for comparison         return str(x) == str(x)[::-1]
