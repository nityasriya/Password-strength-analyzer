Password Strength Analyzer
This project is a simple cybersecurity tool developed using Python to evaluate the strength of a password and provide suggestions for improvement.

Features
- Classifies passwords as Weak, Medium, or Strong  
**Checks for**:
- Minimum length (8+ characters)
- Uppercase and lowercase letters
- Numbers
- Special characters  
- Provides actionable suggestions to improve password security  

How It Works
The analyzer uses conditional logic and regular expressions (regex) to check whether a password meets essential security criteria. Each satisfied condition increases the strength score. Based on the score, the password is categorized, and specific suggestions are given for missing elements.

Technologies Used
- Python  
- Regular Expressions (`re` module)

Example
Input: `abc123`  
Output:  
- Strength: Weak  
- Suggestions:
- Add uppercase letters  
- Add special characters  

Use Case
This project helps users understand how to create strong passwords and highlights basic cybersecurity practices to prevent attacks such as brute force and dictionary attacks. 
