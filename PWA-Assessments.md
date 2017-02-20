Code available in maven project [PWA assessments](https://github.com/arquivo/Pwa-Assessments). Project to evaluate the relevance of the results in the archive.
The objective of the project is to create a platform to evaluate the ranking of [arquivo.pt](http://arquivo.pt), for this a web page, assessments, was created where the user evaluates the returned document for a given search. In order to assist the process, two web pages were created, consensus and review, the first to change some evaluation already done, the second to review the evaluations made.

##Page web

* Assessments: interface responsible for user evaluation, needs authentication.
* Consensus: view used to update the relevance value given in evaluations. From a scale of -1 to 2, where 0 is Do not know and 2 is Very Relevant, needs authentication.
* Review: lists document evaluations per survey, requires authentication.

##Database

![Diagram ER database](https://github.com/arquivo/Pwa-Assessments/blob/master/diagramER-PWAassessments.png)


##



