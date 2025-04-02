* **When**: Every Wednesday
* **Time**: 
  * 09:00 UTC ( Coordinated Universal Time )
  * 11:00 CET/CEST ( Central European Time )
  * 14:30 IST ( India Standard Time )
  * 18:00 JST ( Japan Standard Time )
  * 02:00 AM PST ( Pacific Standard Time )
* **Where**: [sw360 Developer Weekly Meeting (Jitsi) ](https://meet.jit.si/Sw360-DeveloperMeeting-Weekly)
  * Backup meeting: [sw360 Zoom](https://us04web.zoom.us/j/9381796161)

- First regular 10 minutes will be reserved for discuss specific open bugs/features requests as upon mention ahead on the regular agenda

[Pull Request Board](https://github.com/eclipse/sw360/projects/4) | [Issues Board](https://github.com/eclipse/sw360/projects/5)

***

## Meeting Minutes



***
### Open Agenda ( To be discussed in the next meeting )
* Empty
***
### 2024.10.30

* New release [19.0.0-M1](https://github.com/eclipse-sw360/sw360/releases/tag/sw360-19.0.0-M1) tagged for the backend.
* [#2659](https://github.com/eclipse-sw360/sw360/pull/2659) created as first commit with snapshot after release tag.
* Front-end still lint errors in 2-3 sections and should be resolved soon.

***
### 2024.10.23

* New release candidate for backend with tag 19.0.0. RC pull request to be created October 23 Action - @GMishx
  * Will follow the sematic versioning for fixes and features. Eg: 19.0.X for fixes and 19.X.0 for features 
* New Release candidate for front end with tag 0.1.0. Target date is Nov 13th. Action - @helio 
* 

***
### 2024.08.14

* Nouveau ? Straight to Postgres ? The cost of migrate to new CouchDb Nouveau and maintenance and testing is no small. The changes affect even current databases. Should we consider move to Postgres ?
* ORM ? Do Cloudant still makes sense ?

***
### 2024.03.13

* Anupam raises question about couch DB compaction, and deploy SW360 from scratch outside docker.
* Helio gave updates from ORT community days and the possibility of having SW360 to be extended to support more use cases.
* Arun proposes to have offline meeting of project leads to plan the follow up steps. 
* Team agrees to consider an additional community day during the next OSS conference in Europe. (Sept in Austria)
* Gaurav demonstrates Couch DB related changes and updates required for Sw360.


***
### 2024.02.28

* Anupam discusses #23330
* Discussion on open PRs.


***
### 2024.02.07

* Arun proposes to have volunteers for taking notes for Wednesday community calls.
* Discussed issue #2298 from ADV
* closed few PRs & Issues from the list
* Helio suggests not to merge any new UI enhancements until new version
* @smruthi presents possibile reference to new repo structure (related to discussion #2295)
***
### 2024.01.24

* Release management - needs to be discussed, agreed and documented.
* Versioning of REST API
* Expecting a lot of breaking changes in version 19 with NextJS. 
  * No Liferay and 
  * No Postgres
  * Java 17 (minimum)
  * Keycloak authentication
* No major changes in backend until v 19. 
* Cariad, in future will contribute the security  fixes upstream. Helio is working on it.
* Need to check the open security issues for SW360. Should discuss this in next meeting 2024.01.31 @ag4ums
***
### 2023.11.29

Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

* 24 Open PRs - discussion on updates 
* Afsah updates on PR#2221 &2220
* Shruthi demos & discusses Keyclock 

### 2023.11.15

Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

1. Open PR's are reviewed
1. Dashboard feature is discussed. @heliocastro raises few concerns regarding the current logic of having an external script

Discussions

1. How can attachments be managed across different SW360 instances? Alternatives for current approach.
1. @heliocastro mentions the need to break the main branch for bringing in new changes. For update from V.18 to V.19. Will have a follow up meeting to decide the specifics of release management. @anupam mentions the lack of resources to support a maintenance branch. 
1. Test cases for SW360 should be implemented. @heliocastro suggests that to do automated test cases for UI only after change from Liferay. Also  suggests to try it via docker container. @anupam suggests to have a  validation test to be done outside sw360. The need to document the What & How of test use case. 

### 2022.10.12
* Status of package PR
  - Demo was given by Abdul
  - Is in internal review to optimization
  - Enable import from CycloneDX
  - Maybe we add information of which package manager 
* sw360: Lucene must go ...
  * [Couchdb own find](https://docs.couchdb.org/en/stable/api/database/find.html)
    - Verify indexes usage and necessity of reindex before user return
* sw360-frontend: App routing ftw.
  * [NextJS app router](https://nextjs.org/docs/app)




***
### 2022.10.12

Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-08-24+)
* [Merged Pull Requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-08-24+)

* **Discussed Topics**
   * Docker file - issue in dependency download
   * Rename `lib-datahandler`to `datahandler`


### 2022.08.24

Chair: [@Kouki](https://github.com/koukihama)
Notes: [@Kouki](https://github.com/koukihama)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-08-03+)
* [Merged Pull Requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-08-03+)
* **Discussed Topics**
   * https://github.com/eclipse/sw360/issues/1616
   * ECC tab dont have dependesies info
   * Disscution about version up will be hold on next arcitecture meeting



### 2022.08.17
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-08-03+)
* [Merged Pull Requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-08-03+)
* **Discussed Topics**
   * SW360 Client update required for ORT
   * Nomination process for new committers 
   * Initial discussion on [issue 1611](https://github.com/eclipse/sw360/issues/1611) 


### 2022.08.10
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-07-27+) 
* [Merged Pull Requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-07-27+)
* **Discussed Topics**
  * Proposal from Arun regarding implementing GDPR compliance for SW360 tool. Further discussion to be done on the core aspects of user management that gets affected when this feature is implemented,. 
***
### 2022.08.03
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@arunazhakesan](https://github.com/arunazhakesan)

* No New Issues since 2022.07.27
* No new Merged pull requests since 2022.07.27
* ** Discussed Topics**
  * Proposal from Arun regarding a public instance of SW360 (without Project module) to share clearing information to larger audience. Further discussion to be done on the final plan.


### 2022.07.27
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-07-20)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-07-20)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * Warnings and sanitize code: Current codebase is issuing several simple warnings and should be considered a taskforce to clean up this to make easy modernization of sw360.
  * Liferay migration and do a merge + stabilization stage instead of wait to solve
  * Slack and new rules
  * @katharina - Documentation - We have a possible technical writer
  * New contributors - How speed up adoption - Who is in charge (anynone ?)

***

### 2022.07.20
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-07-13)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-07-13)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

***

### 2022.07.13
Chair: [@Kouki](https://github.com/koukihama)
Notes: [@Kouki](https://github.com/koukihama)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-29)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-29)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * [feat(ui):filter active users](https://github.com/eclipse/sw360/pull/1590)
    *  No reviewer, but Hama will check it quickly before reviewer are assigned officially.
  * [SPDX function](https://github.com/eclipse/sw360/pull/1503)
    * Toshiba plan to split 3 PR, "New SPDX library", "Edit/show SPDX info", "Import SPDX files"
    * Need to discuss about "Import SPDX files" more
  * Update presentation pages in sw360 web site
    * https://www.eclipse.org/sw360/presentations/
  * Kouki Hama is making roadmap project with [this file](https://github.com/eclipse/sw360/files/8823661/20220531-Roadmap.SW60-public.xlsx) 
  * Anupam will back next meeting.


***

### 2022.07.06
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-22)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-22)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
    * [Do not copy sv](https://github.com/eclipse/sw360/pull/1580)
    * [Display AssessmentSummary Info from CLI](https://github.com/eclipse/sw360/pull/1578)
    * [User can set Group name freely](https://github.com/eclipse/sw360/pull/1581)
    * [select your group in Project page by grid](https://github.com/eclipse/sw360/pull/1575)
    * [Update docker and thrift](https://github.com/eclipse/sw360/pull/1570)
  
  * Possible SPDX opportunity due TOSHIBA upcoming pull request. Should be discussed as topic for architectural meeting
  * New Website is live. Working on documentation started

***


### 2022.06.29
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-22)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-22)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

***

### 2022.06.22
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-15)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-15)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
    * [Change files for tagging](https://github.com/eclipse/sw360/pull/1568)
  * **CHORES** - Agreed on archiving
  * **NEW WEBSITE** - Agreed to go ahead with Pull Request

***

### 2022.06.15
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-08)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-08)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

* Discussed topics
  * [@Le Tien](https://github.com/tienlee) presented [Project and Release dependency network management](https://github.com/eclipse/sw360/pull/1553) - Decision when the PR series start to be merged, before next release or after
  * [@koukihama](https://github.com/KoukiHama) - Started populate the [roadmap project](https://github.com/orgs/eclipse/projects/20/views/1)

**SET BRANCH CHANGE DATE: 06.07.22**

***

### 2022.06.08
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-06-01)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-06-01)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

***

### 2022.06.01
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-05-25)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-05-25)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * Katharina request the update of Visions on sw360 homepage
  * Roadmap alignment still on track ( or road :-) )

***

### 2022.05.25
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-05-18)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-05-18)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * [@shi9qiu](https://github.com/shi9qiu) plan to introduce his new idea about management to components
  * [@helio](https://github.com/heliocastro) Place to move sw360 info from Wiki ?
dependency 

***

### 2022.05.18
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-05-11)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-05-11)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * Roadmap and Architecture meetings

* Discussed topics
  * Postponed roadmap alignment due general holidays starting on Europe
  * Architecture meeting will be done 30 minutes before regular meeting. [@Anupam](https://github.com/ag4ums) will senfd invite

  **HOT TOPIC**
  **Two weeks notice from NOW to rename branch from master to main**

***

### 2022.05.11
Chair: [@Anupam](https://github.com/ag4ums)
Notes:[@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-05-04)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-05-04)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

***

### 2022.05.04
Chair: [@Anupam](https://github.com/ag4ums)
Notes: [@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-04-27)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-04-27)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)

  * Multiple subjects discussions
    * Leverage on Gradle build

***

### 2022.04.27
Chair: [@Anupam](https://github.com/ag4ums)
Notes:[@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-04-06)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-04-06)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
    * [chores(upgrade): Upgrade Liferay to 7.4.3.18 GA18](https://github.com/eclipse/sw360/pull/1508)
    * [(chores): fix security vulnerabilities](https://github.com/eclipse/sw360/pull/1482)
    * [feat(exportExcel): Generate and save excel to file system, Download generated file with token](https://github.com/eclipse/sw360/pull/1477)
    * [Manage release/component by purl(package-url)](https://github.com/eclipse/sw360/issues/1033)

  * Multiple subjects discussions
    * Merge Siemens ( and other companies ) to sw360 main roadmap to become a single unique one
    * Importance of purl now and possible inclusion
    * Database move from couchdb and migration test client
    * Liferay migration to new codebase
    * Can we go to gradle ?

***

### 2022.04.06
Chair: [@Anupam](https://github.com/ag4ums)
Notes:[@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-03-30)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-03-30)

* Agenda Topics
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * Component Release relationships and  project types are hardcoded in java code.  [Issue ](https://github.com/eclipse/sw360/issues/1497) & [Comment in Slack](https://sw360chat.slack.com/archives/C68C2RYS3/p1648660442351959?thread_ts=1648552158.106709&cid=C68C2RYS3)  ( [@alpianon
](https://github.com/alpianon) )
  * Demo about new function for Department Management https://github.com/eclipse/sw360/issues/1439 ([@tienlee](https://github.com/tienlee) & [@koukihama](https://github.com/KoukiHama)  )
  * How to explain better the Eclipse process to people has a easy step in (All attendees in telco )

***

### 2022.03.30
Chair: [@Anupam](https://github.com/ag4ums)
Notes:[@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-03-23)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-03-23)

* Agenda Topics:
  * 10 minutes - [Pull Request discussion](https://github.com/eclipse/sw360/projects/4)
  * Reduce the amount of ways to deploy sw360 ? ( Review )
  * [@helio](https://github.com/heliocastro) - Request from openchain members what they are using
  * Simple way to mark spontaneous meetings. Jitsi platform is stable, and good center of contact. We need now a formal way to set on demand meetings.
  * Change of meeting time due CEST ( Central European Summer Time )


### 2022.03.23
Chair: [@Anupam](https://github.com/ag4ums)
Notes:[@helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-03-16)
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-03-16)

* Agenda Topics:
  * POC for new interface ( demo [@helio](https://github.com/heliocastro) )
  * Self merge mistake and how to mitigate
    * We keep the self care process. No need to request strict measures for Eclipse maintainers.
  * New projects interface. Do you know that we have a [Pull Request Board](https://github.com/eclipse/sw360/projects/5) and an [Issues Board](https://github.com/eclipse/sw360/projects/4). The previous Triage Bug meeting failed due not formal meeting date. Can we use Github ?
    * Partially agreed. Need to put efforts on it.

* Open Discussion
  * Pull request: [#1477 - Generate and save excel to file system, Download generated file with token](https://github.com/eclipse/sw360/pull/1477) - [@Anupam](https://github.com/ag4ums) mentioned possible workaround. No easy solution foresee yet
  * Pull request: [#1476 - modify translation for search function](https://github.com/eclipse/sw360/pull/1486) - (https://github.com/KoukiHama) remember the open PR. Minor changes should be easy to do verification
  * Bug Triage meeting marked for 2022.04.25

***

### 2022.03.16
Chair:[@Helio](https://github.com/heliocastro)
Notes:[@Michael](https://github.com/mcjaeger)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-03-9)
  * new issue: presented openidconnect: unable to fetch user issue. no solution so far, need further investigation
* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-03-9)

* News: new interface (action: replace liferay)
  * Helio talks about the new interface working, will be shown soon
  * almost all tabs covered
  * based on https://svelte.dev/ for building elements
  * based on tailwind for layout and appearance
  * (Helio shows explains code structure of the implementation) 
  * initial goal: assess if that is a viable to way to go ahead

* There isa meeting proposed for talking about *How do people use sw360?*
  * more info: https://sw360chat.slack.com/archives/C68C2RYS3/p1647268142179459
  * will be on April 1st 2022
  * details presented soon.

***
 
### 2022.03.09
Chair: [@Anupam](https://github.com/ag4ums)
Meeting Notes: [@Helio](https://github.com/heliocastro)

* [New Issues](https://github.com/eclipse/sw360/issues?q=is%3Aissue+is%3Aopen+created%3A%3E2022-03-02)
* [Merged pull requests)](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-03-02)
- CVE endpoints
  - [@helio](https://github.com/heliocastro) will inquiry on OpenChain members  
- [PR 1473 Project Vulnerability by external ID](https://github.com/eclipse/sw360/pull/1473)
  - Assigned to: [@Anupam](https://github.com/ag4ums)
- [PR 1476 Docker Fossology decouple](https://github.com/eclipse/sw360/pull/1476)
  - Assigned to [@mcjaeger](https://github.com/mcjaeger)
- Status of Github Dependabot
  - Reported WIP by [@abdul](https://github.com/akapti)
    - Issue assigned: https://github.com/eclipse/sw360/issues/1481
- [Bug 1478 Fossology Upload Scan](https://github.com/eclipse/sw360/issues/1478)
  - Recognized as Fossology bug. A fossology bug should be open and assign the respective url 
- Commiters 101: Merge on master process ( reviewers x timing ) ?
  - Pull request is always need to be reviewed
  - [@mcjaeger](https://github.com/mcjaeger) Suggested to do a often cleanup of pull requests, setting date by this group

***

### 2022.03.02

Chair: [@Anupam](https://github.com/ag4ums)
Meeting Notes: [@Helio](https://github.com/heliocastro)

* [Merged pull requests](https://github.com/eclipse/sw360/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E2022-02-23)
* [Pull request 1274](https://github.com/eclipse/sw360/pull/1274) - Decided to left it open [@Anupam](https://github.com/ag4ums)
* **Angular UI** - Code is old and not simply portable to modern NodeJS. Second attempt will be done with old release to evaluate properly if it is still valid to use it. [@Helio](https://github.com/heliocastro)
* **SPDX report** Toshiba has advanced on their [fork branch](https://github.com/toshiba/sw360/tree/dev/feature-spdx_information_management). Not yet ready for pull request. [@Kouki Hama](https://github.com/KoukiHama)   
* sw360 Process Meeting **@Katharina Ettinger**
  * Setting the sw360 exchange at April 1st @ Katharina
  * Communicate to the tooling group [@Anupam](https://github.com/ag4ums)
  * Communicate to OpenChain [@Helio](https://github.com/heliocastro)