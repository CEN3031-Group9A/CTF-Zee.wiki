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

###Event Organizer's View###
The CTF event organizer also needs certain functions to be available for setting up as well as administering the CTF event.  
1)  **Challenge-board Creation** - The event organizer should have access to a farily straightforward method of defining challenge categories, and subsequently adding challenges (with point values and flag values) to the challenge board.  
2)  **Event Deployment** - The event organizer should be able to toggle the event from a dormant to active state, so as to prevent premature (or overdue) participation.  
3)  **User/Team management** - The event organizer should be able to manually manage the team and user roles in the case that team-switching (or renaming, or any other team/member related actions) is locked-down but needed.  
4)  **Usage Metrics** - The event organizer should be able to receive detailed analysis of the web-app's usage including page visits, link clicks, challenge solve rates, user/team statistics.  These will be valuable for the organizer to design better CTFs as well as potentially identify abuse or misuse of the site itself.

----------

##Resources##
http://ctfd.io  
http://ctftime.org


----------

##Questions to ask Doug##  
1)  What features does CTFd have that you want to keep?  
  a)  key submission (regex vs literal)
  b)  User/Team registration  
  c)  Admin challengeboard creation  

2)  What features would you like to add?   
  a)  User/Team registration  
  b)  theming/styling (challenge board orientation, colors, images)  
  c)  OpenID integration  
  d)  IRC interface

3) What about CTFd wasn't flexible enough?  
  a) not enough features in admin?  
  b) Better score graph?  
  c) More streamlined interface?  

