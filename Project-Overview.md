# History
This project(Django design) was originally started by the Tooltron team(Julian Binder, Nishant Pol, and Tom Mullins).  Tom was in charge of creating the majority of the Django CRM system which's purpose it was to determine from an RFID if a particular user was authorized to use a machine.  This evolved into a new CRM system that officers have been using since then to register new members.


Early Fall 2014 Brent Strysko saw this system as an opportunity to work towards solving several goals listed below:

* Have more than just officers build "infrastructure" for the club (ex. Tooltron, clock, etc)
* Infrastructure projects, unlike other projects are by design in the "always-on" state.  There should be an easy way to programmatically interact with these projects.
* Lower the barrier to entry for new members to feel they are building something useful.  Blinking an LED on an Arduino is a good starting point but wouldn't having a message be spoken on the club speakers be cooler if it was controlled by an Arduino with the same level of complexity as a blinking LED.
* Lower the barrier to entry for communication between users to projects(UTP) and projects to projects(PTP)
* Allow club related data to be easily programmatically accessible to allow more members to be inspired to build more types of unique systems
* Allow club information to easily be updated but also organized(not just a wiki list)

As he started developing the project to accomplish these goals he was advised to also build a new website, one that could easily be updated as the current website could not be edited without SSHing into Roboclub8.  Since the website could use the same data already exposed by the CRM system this was a logical choice.  On November 1st 2014 the old website was replaced with this system.

# Current Mission

This project's purpose is to lower the barrier to entry to creating a "connected club".  