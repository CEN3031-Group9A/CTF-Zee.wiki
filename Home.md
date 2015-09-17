Welcome to the CTF-Zee wiki!


This is where we'll post resources concerning the development of the CTF-Zee framework.

##What is a CTF?##
CTF, or Capture the Flag, events come in two main forms: Jeopardy style and Attack-and-Defend style.  The purpose of a CTF event is to allow cyber-security students and professionals a chance to participate in a game of wits; each participant (and team) are presented with a series of challenges which fall into broad categories relating to computer security.  


Some challenges may have the hacker reverse-engineering a binary, others may have them cracking a cipher to recover a secret message.  Some will have the participant attacking a webApp through a MySQL database + injection.  The goal of each challenge is the same: to recover a flag (or key) which usually looks like a hashing algorithm output ('77237efc239919a40a911950f635e254c03c4f4d').  


Like our favorite Trebek-hosted show Jeopardy, jeopardy-style CTFs have these challenges organized into categories, with increasing point values associated with more difficult challenges.  Every flag submission by a team nets that team points, the totals of which are compared to rank each participating teams place in the overall competition.

##What is a scoreboard?##
An integral part of any CTF event is the scoreboard.  The scoreboard serves two major purposes:  To allow the event organizer to administer the CTF event, and to provide an interface for the participants to interact with the CTF and its challenges.


###Hacker's view###
The CTF event participants ('hackers') need certain functions to be provided by the scoreboard.  
1)  **Challenge Presentation** - The hacker needs to be able to access the challenges to participate in the event.  A web interface is intuitive and provides flexibility in how the challenge itself is presented.  

2)  **Flag Submission** - The hacker should have a way to submit the flag(s) that s/he has captured.  Again, a web interface is well-suited to this task (e.g., as opposed to e-mail).  

3)  **Team/User Registration** - The hacker would like some personalized feedback from the event (like knowing how many points they've accrued or which challenges they've solved) and this requires the ability to register with the site. Additionally, any individual hacker would like the ability to join a team of friends or like-minded individuals to tackle the event jointly.