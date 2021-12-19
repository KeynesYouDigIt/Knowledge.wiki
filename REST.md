REpresentational State Transfer (REST) is a set of architectural principals that were key for the WWW, and describe how a distributed interactive media[^1] system should behave.

REST came from [Roy Fielding's dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm). My notes - [[Roy Fielding REST dissertation]]



More commonly, in web development, RESTful practices describe precisely how web APIs should use HTTP in a way that conforms well to RESTful principals. Requests to URIs state what they would like to do with the resource using HTTP's methods (GET, POST, etc) and responses represent the resource in its original state (when retrieved using GET) or new state (changed using POST, PUT, PATCH, potentially others).


(Some good thoughts comparing REST as a loose collection of principles v SOAP, a formal protocol)[https://github.com/KeynesYouDigIt/Knowledge/wiki/1.4-Encoding-and-Evolution#services-rest-rpc]

[^1] REST focuses on Hyper - [media](https://en.wikipedia.org/wiki/Hypermedia) & [text](https://en.wikipedia.org/wiki/Hypertext)