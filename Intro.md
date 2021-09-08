# Codeblock car
The CodeBlock Car is new and interactive way for young students to learn basic logical thinking outside of the classroom. By providing the young students with a robotic car, a set of problems and block based programming solution to resolve the problems, these students are expected to learn basic logical thinking.

## Our Aims
- Teach young students logical thinking
- Provide an interactive and visual learning experience

## Our Challenges
- Car
	- How to get the car to connect to WiFi?
	- How to turn the car?
- Learning process
	- How do we teach the kids logical thinking with this robotic car?
	- How do we come up with problems that are interesting?
- Web-portal
	- Authentication process of connecting the car to the web-portal
	- Sending commands to the car
	- How do we come up with an interactive platform that engages younger students and get them thinking logically?
- Security
	- How do we prevent another person from hijacking a car?
	- What if other people from the internet hacks the web-portal?


## Our Solutions
- Car
	- As of 08/09/2021, no materials regarding the movement of the car and WiFi connection techniques relating to the car have not been taught. Will update solution at a later date.
	- Possible idea of controlling the car using IR sensor is using heat pads to signal the end of current instruction execution and start of next instruction execution
- Learning process
	- Scratch programming
	- Pre-determined problems will be designed for the students to solve
- Web-portal
	- Web-portal backend tbd (Ideas include flask, html + php + js, node.js)
	- UUIDs tagged to the cars provide a simple authentication process
	- 2FA authentication could be considered to frequently change OTP
	- Sending commands to the car could be done via WiFi connection
- Security
	- Each car should have a UUID tagged to it to prevent hijacking and allowing unique identification
	- Once a car is logged in, no other people may log in using the same UUID (session counter)
	- OWASP top 10


# Our team
- CHAM ZHENG HAN DONOVAN
- DYLAN MICHAEL OGLE
- CHAN SI EN IVAN
- SEE RUI LING
- ZURIEL NICHOLAS CHING FEI