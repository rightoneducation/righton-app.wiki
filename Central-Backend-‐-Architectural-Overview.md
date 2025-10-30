## RightOn Central Backend Design Walkthrough
![Screenshot 2025-10-30 at 3 18 20 pm](https://github.com/user-attachments/assets/7fe55cb5-0982-46df-b99d-c987ce44cf0b)

## Why do we do this?
* Architecture has been designed around highest frequency queries first (in alignment with AWS docs)
* Fetching games and questions, and allowing individuals to view nested content (questions in games etc), is the highest frequency query
* Every time you click on a page, we are going to fetch along those lines
* Above backend org allows us to fetch all content via a single GraphQL API call, in a way that is performative and supports all the filtering, sorting and searching requirements

## Lower frequency queries are not optimized for:
* Operations that stay within the three columns above stay performative and optimized. 
* Any operations that overlap those columns are not optimal though.

## Why is that?
* Here’s why - a comparison:

### Optimal Query Example - Retrieve a Public Game with 3 Public Questions
![Screenshot 2025-10-30 at 3 20 55 pm](https://github.com/user-attachments/assets/8283b0c2-70ff-450a-bda8-d6924beb93fc)

Total Query Count: 1

### Suboptimal Query Example - Convert a Public Game with 3 Public Questions to a Private Game with 3 Private Questions
![Screenshot 2025-10-30 at 3 21 00 pm](https://github.com/user-attachments/assets/309cadca-a6e0-4bab-8d8b-a15096fe69b8)

Total Query Count: 

* Create private game
* Create private question 1
* Create private question 2
* Create private question 3
* Create join table connection between private game and question 1
* Create join table connection between private game and question 2
* Create join table connection between private game and question 3

* Delete public game
* Delete public question 1
* Delete public question 2
* Delete public question 3
* Delete joint table connection between public game and question 1
* Delete joint table connection between public game and question 2
* Delete joint table connection between public game and question 3

Total: 14
