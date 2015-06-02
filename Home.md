#Welcome to the OWAES wiki!

##What is OWAES?
* [Who?](#)
* [Why?/Goal?](#)
* [Sponsors](#)

##Getting started<br>

###1. Repository structure<br>
The repository has 4 branches “0-work”, “1-dev”, “2-beta” & “master”.<br>
0-work is where developers will work on. Which means, every collaborator must work on this branch.<br>
1-dev is used when 0-work has working code by merging 0-work into 1-dev.<br>
2-beta is used the same way as 1-dev if the code on 1-dev has passed the tests.<br>
And last the master branch will contain code from 2-beta after satisfying tests.<br>

###2. Deployments<br>
Each branch represents a state and are deployed on different domains with different databases.<br>
0-work: [https://work.owaes.org](https://work.owaes.org) (introduction new features and very little test data)<br>
1-dev: [https://dev.owaes.org](https://dev.owaes.org) (new features and dummy data, more or less a closed beta)<br>
2-beta: [https://demo.owaes.org](https://demo.owaes.org/login.php?demo) (open beta with data inserted by anyone)<br>
master: [https://start.owaes.org](https://start.owaes.org) (end version with stable features and real data from members)<br>

* [Setting up a development environment](Setting-up-a-development-environment)
* [Using Git](using-git)
* [Reporting a bug](#)

##Contributing
You can contribute by [forking OWAES](https://github.com/owaes/owaes#fork-destination-box) and sending pull requests afterwards.
* [Guidelines for accepting pull requests](Guidelines-for-accepting-pull-requests)

##Documentation
* [Everything to know about the database](https://github.com/Manuel-Dellisse/owaes/blob/master/documentations/Documentation_OWAES-Database.pdf)
* [Website file structure](https://github.com/Manuel-Dellisse/owaes/blob/master/documentations/Documentation_OWAES-Structure.pdf)
* [Git scenario's with screenshots](https://github.com/Manuel-Dellisse/owaes/blob/master/documentations/git-doc.pdf)

More information at [FAQ](*).