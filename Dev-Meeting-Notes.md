### Meeting 2014-05-06

<dl><dt>Chair</dt><dd>joet</dd>
<dt>Notes</dt><dd>vitorbaptista</dd></dl>

[Pull Requests (44 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)
* [#1665](https://github.com/ckan/ckan/issues/1665) - take care with how this changes the organization permissions as well (nigelb)
* [#1679](https://github.com/ckan/ckan/issues/1679) - everyone agrees that it's a cool feature, but needs more discussion. we will revisit, please add your comments to the PR. (wardi)
* [#1697](https://github.com/ckan/ckan/issues/1697) - needs more convincing. vitor will add a good test name that's over the line length limit to prove the point (vitorbaptista)
* [#1659](https://github.com/ckan/ckan/issues/1659) - 2-stage dataset create is done, just missing (frontend) tests (vitorbaptista)

[Issues (221 open)](https://github.com/okfn/ckan/issues?state=open)

General Questions:
* nigelb: Do we land UI changes without tests or do we write old tests rather than no tests?
  * we wondered what' s the issue with webtest. Nigel suggested doing integration tests with webtest through the controllers, and capybara (or something else) for pages that need javascript.
  * Ian would like to unit test controllers. Nigel disagrees, saying that controllers are an integration point, so we shouldn't test them in isolation. Using webtest for controllers is fine. And we can use something for integration tests with javascript later.
  * All in all, we felt webtest was good, but we would like to hear seanh/amercader opinions on this. Nigel'll mail ckan-dev talking about it.
* vitorbaptista: pull requests with commit messages not following our guidelines
  * ask the person sending the PR to read http://docs.ckan.org/en/latest/contributing/commit-messages.html


### Meeting 2014-05-01

<dl><dt>Chair</dt><dd>amercader</dd>
<dt>Notes</dt><dd>nigelb</dd></dl>

[Pull Requests (48 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)
* [#1692](https://github.com/ckan/ckan/issues/1692) assigned to vitor
* re: clean_action pull requst, it breaks calling dataset_show instead of package_show

[Issues (230 open)](https://github.com/okfn/ckan/issues?state=open)
* [#1696](https://github.com/ckan/ckan/issues/1696) nigel to take a look. reproducable.
* [#1694](https://github.com/ckan/ckan/issues/1694) sean will fix.
* [#1598](https://github.com/ckan/ckan/issues/1598) If you hit the back button in the third page, the data in the third page is lost. The two state data creation might help. The state gets messed up by the package controller. There's no easy solution. We could use hidden fields without breaking customization.

General Questions:
  * amercader: Proposal, dev polls. To know more about the ecosystem, help decide roadmap and recruit help
    * Deployment: What OS do you use, Source install or package, How do you find the install instructions? Solr/ Postgres same machine, What OS would you like to see supported, Would you be willing to help test new releases on your distro? - generally agreed this is a good idea. amercader will setup a demo by next week.

### Meeting 2014-04-29

<dl><dt>Chair</dt><dd>wardi</dd>
<dt>Notes</dt><dd>nigelb</dd></dl>

[Pull Requests (47 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)
* [#1692](https://github.com/ckan/ckan/issues/1692) sean assigned
* [#1617](https://github.com/ckan/ckan/issues/1617) discussion continued, sean to merge soon
* [#1685](https://github.com/ckan/ckan/issues/1685) joe
* [#1684](https://github.com/ckan/ckan/issues/1684) joe
* [#1683](https://github.com/ckan/ckan/issues/1683) wardi
* [#1682](https://github.com/ckan/ckan/issues/1682) wardi
* [#1677](https://github.com/ckan/ckan/issues/1677) vitor
* [#1679](https://github.com/ckan/ckan/issues/1679) nigelb
* [#1680](https://github.com/ckan/ckan/issues/1680) vitor
* [#291](https://github.com/ckan/ckan/issues/291) nigelb
* [#1673](https://github.com/ckan/ckan/issues/1673) wardi
* [#1503](https://github.com/ckan/ckan/issues/1503) sean to add new text
* [#1671](https://github.com/ckan/ckan/issues/1671) nigelb

[Issues (231 open)](https://github.com/okfn/ckan/issues?state=open)
* [#1693](https://github.com/ckan/ckan/issues/1693) sean to reply
* [#1691](https://github.com/ckan/ckan/issues/1691) Documentation talks about old version of UI. Assigned to vitor.
* [#1690](https://github.com/ckan/ckan/issues/1690) Activity stream can be disabled, but not revisions. Sean to close.
* [#1688](https://github.com/ckan/ckan/issues/1688) wardi was trying get support for idea of removing draft stage. marked as good for contribution.
* [#1687](https://github.com/ckan/ckan/issues/1687) context should not be in templates because of how it tightly coupled. Use get_action helper instead. Jinja has scoping problems when you use set. In other frameworks you would use a dictionary. c is messy and hard to track. Generally agreed that not using c is a good thing.
* [#1686](https://github.com/ckan/ckan/issues/1686) But calling action functions from template not liked generally.
* [#1681](https://github.com/ckan/ckan/issues/1681) It's kinda hard writing an expression to catch all domains and all email possibilities.
* [#1678](https://github.com/ckan/ckan/issues/1678) wardi fixed it.
* [#1676](https://github.com/ckan/ckan/issues/1676) assigned to adria
* [#1675](https://github.com/ckan/ckan/issues/1675) general instructions/fixing https issues. talk to other people who have deployed ckan.

General Questions:
* [ckanext-realtime plugin by Justas Azna (reederz)] ( https://github.com/alexandrainst/ckanext-realtime  )
Jutas joined us to talk about it. It observes datastores in real-time. It can makes websockets available to observe datastore. It's an internship project. There's documentation and tests. Once you setup the datastore, you need to make an API call which inserts a trigger. Uses postgres to listen to real time changes. There's a datastore listener script which listens for this, which sends to ckan to redis which sends to websocket server. There's a twisted eventloop between redis and websocket. Just calling the API makes it observable. It has some limitations. Currently, there can only be one websocket connection because it needs authentication and one API key can only get one connection. Justus is going to change it. It wouldn't be an additional load. May need to add multiple websocket servers.
* vitor: convert issues to pull requests - use "hub pull-request -i <issue-number>" (https://github.com/github/hub). Easy to convert issue to pull request. P

### Meeting 2014-04-24

<dl><dt>Chair</dt><dd>seanh</dd>
<dt>Notes</dt><dd>Ian</dd></dl>

[Pull Requests (39 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)
* [#1667](https://github.com/ckan/ckan/issues/1667) break long title words - nigel to review
* [#1666](https://github.com/ckan/ckan/issues/1666) fix for serious errors to data pusher - need a decision on front end tests to add a test, joe to review
* [#1503](https://github.com/ckan/ckan/issues/1503) two-licenses issue - continued discussion on ambiguity, discusson to continue on pull request
* [#1664](https://github.com/ckan/ckan/issues/1664) package_create/update auth fix - adria to review, sean to comment on how to add test
* [#1251](https://github.com/ckan/ckan/issues/1251) resource views - continued work, adria to review
* [#1663](https://github.com/ckan/ckan/issues/1663) remove repeated string - vitor assigned
* [#1617](https://github.com/ckan/ckan/issues/1617) DetachedInstanceError - when new session is created old one is closed automatically, leading to a DetachedInstanceError later on, nigel has a fix but further explanation is requested. deep ckan knowledge required
* [#1656](https://github.com/ckan/ckan/issues/1656) paster db clean fix - seanh assigned
* [#1412](https://github.com/ckan/ckan/issues/1412) regenerate api keys - needs more tests joe reviewing, currently only usable from the front end. multiple api keys? possibly in the future

[Issues (212 open)](https://github.com/okfn/ckan/issues?state=open)
* [#1668](https://github.com/ckan/ckan/issues/1668) deleted user bug - nigel assigned
* [#1665](https://github.com/ckan/ckan/issues/1665) group auth for logged in user - possibly not complicated to implement, need to investigate why feature was removed in the first place - vitor volunteered
* [#1662](https://github.com/ckan/ckan/issues/1662) can't deprecate with maintain.deprecated - likely decorator broken on object or controller method, possibly not designed for use around actions - joe to take a look

General Questions:
* joet: turn off openid by default? - to proceed
* joet: passlib is ok? https://github.com/ckan/ckan/pull/1658 agreed a great idea, work to continue and multiple reviewers to be requested when ready
* nigel: email hash https://github.com/ckan/ckan/pull/1657 helper function vs. special context vs. sysadmin access to user_list action, nigel to work on removing from api while still supporting gravatar in the user list controller
* seanh: DetachedInstanceError questions, discussion of controller, logic, model layers. discussed adding to description to contribting docs along with guidance about how to avoid replicating old code. session and model objects in context? are they singletons? No: session is per-request. model is passed because model.session might create a new session or return the existing one. model is also possibly good for mocking in tests.


### Meeting 2014-04-22

<dl><dt>Chair</dt><dd>Adria</dd>
<dt>Notes</dt><dd>Ian</dd></dl>

[Pull Requests (33 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)
* [#1656](https://github.com/ckan/ckan/issues/1656) joe to add some notes to docstring
* [#1412](https://github.com/ckan/ckan/issues/1412) joe to look at it
* [#1617](https://github.com/ckan/ckan/issues/1617) ready for review, assigned to sean
* [#1655](https://github.com/ckan/ckan/issues/1655) nigel assigned
* [#1654](https://github.com/ckan/ckan/issues/1654) wardi assigned
* [#1652](https://github.com/ckan/ckan/issues/1652) nigel assigned

[Issues (207 open)](https://github.com/okfn/ckan/issues?state=open)
* [#1651](https://github.com/ckan/ckan/issues/1651) ubuntu 14.04 LTS support, ongoing

General Questions:
* nigelb: Documentation or UI for revisions. https://github.com/ckan/ideas-and-roadmap/issues/41 proposal to merge the revision information into the activities. First, revision/diff page can be resurrected https://github.com/ckan/ideas-and-roadmap/issues/33  https://github.com/ckan/ckan/pull/1590 based on activity and resource data that already exists in the database
* amercader: coveralls comments: can we turn them off? coveralls creates a lot of noise in emails, particlarly for small changes. can we set a threshold for the % change that creates an notification? yes https://coveralls.io/docs/notifications can we get notifications if it drops below 80%? vitor to investigate
* wardi: workflow plugins based on activities model: https://github.com/ckan/ideas-and-roadmap/issues/45 the future! we just need funding (wardi) JSON Patch is a thing and has a python implementation http://jsonpatch.com/ https://tools.ietf.org/html/rfc6902
* vitor: pull requests that lower our test coverage implement a policy on acceptance of patches that lower coverage? vitorbaptista is going to write some guidelines into the contributing docs and core devs will be stricter with their own PRs


### Meeting 2014-04-17

<dl><dt>Chair</dt><dd>Adria</dd>
<dt>Notes</dt><dd>Nigel</dd></dl>


[Pull Requests (30 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)

* [#1251](https://github.com/ckan/ckan/issues/1251): sean is looking
* [#1641](https://github.com/ckan/ckan/issues/1641): still WIP.
* [#1550](https://github.com/ckan/ckan/issues/1550): nigel still working
* [#1539](https://github.com/ckan/ckan/issues/1539): adria got volunteered at the last meeting

[Issues (205 open)](https://github.com/okfn/ckan/issues?state=open)
* [#1649](https://github.com/ckan/ckan/issues/1649), [#1648](https://github.com/ckan/ckan/issues/1648), [#1647](https://github.com/ckan/ckan/issues/1647): All of them are correct. Someone needs to review and fix it. We'll ask Ross to take a look and review on Tuesday again if he doesn't want to.
* [#1646](https://github.com/ckan/ckan/issues/1646): nigel
* [#1643](https://github.com/ckan/ckan/issues/1643): It may potentially need to be removed. A type of homepage might show facets, need digging. This also assumes that there's only one type of package. It could be used in a different type of home page. We could change it so that you can request facets instead of having them declared in your controller.

General Questions:
* [CLA Feedback](https://github.com/ckan/cla).
  * Background: As we started the CKAN Association and moved to encouraging more contributions - we needed to get the legal status of CKAN core code on better footing. We (mostly Ira) explored both licence agreements and copyright assignments. Legally we are better protected with copyright assignment (presenting a united front to any who may want to challenge / sue), but data.gov.uk and others presented a strong preference for licencing agreement instead. We also reviewed all the various options that other open source projects and foundations use (usually a mix of the two). Ira talked lots to the JQuery Director who both have copyright assignement (for core devs) and licence agreements for others. After talking to the OKF lawyer, we decided to re-use their agreement (see here: http://contribute.jquery.org/CLA/) which they gave us permission for, with a few small tweaks our lawyer suggested. This meant that we take on less risk, using an agreement that already exists and has been used ‘in the wild’ and hence has set a precedent for how any legal challenges and complications are handled and how well this stands up in court etc.
   * From Meeting: We all agree that we need but the proposed one has issues raised on the repo. The issues raised are not resolved yet. The issues would prefer to be closed when the person who opened it is happy with the response, but we shouldn't bikeshed and decide on a process. Rufus has responded and the dev team will chase it. Most people who have contributed have been employed by Open Knowledge, so historical contributors aren't that big of a problem. Going forward, we need to get it setup for new people contributing. How does this affect extensions? How are things on github.com/ckan considered core and do we make github.com/ckan similarly licensed and marked as core? Extensions need to be published anyway under AGPL. Someone that has been given the CKAN produce re-licensed would have difficulty with extensions. Anyone who created an issue on the cla needs to reply about issue, so we can keep the discussion moving. nigel to arrange meeting to discuss remaining issues in 2 weeks. 
* Office hours. Rufus suggested and the people who want to come in are not peple who want to discuss things. Related issue people in the US who want to make it to the meetings, but the meetings are difficult for the US. From a user POV, this is great, but dev POV, this may end up being dedicated support time. The name is important and "office hours" might convey the wrong meaning. The discussions that we wanted part of it sounded good. Rufus is willing to step up and run a community hangout but needs someone from the tech team to help out. People should propose what they want to talk about. Ira suggested that this needs to be about QA, roadmap, etc. We generally think this is a good idea.
* (adam) Persistent Hangout? Adam to setup a persistent hangout. - https://plus.google.com/hangouts/_/okfn.org/ckan-dev-call
* (amercader) Supporting Ubuntu 14.04. Should we support 12.04 and 14.04 at the same time? It also switches to Python 3. Adria will create a new issue and we can start tracking this in there. Do we drop support for 12.04? We can't drop support easily. We could perhaps setup travis for 14.04 and also think about packages.
* (ira) Frequency of server or internal errors on demo; is this across all of ckan? who looks at logs? why is this so flaky? Demo is flaky for various reasons. Nigel to talk to Ira. David suggested setting up sentry.
* (amercader) 2.2.1 needs to happen. There are enough bugs to justify this. If you think something needs to be backported, tag it as such.
* (ira) possible for previews for what the resource file looks on the dataset page. Like a thumbnail of it. Potentially a great extension. If there's already a graph, a thumbnail of it will be really engaging. Potentially do it from a datapusher sort of thing in an extension. Ira to go and get *lots* of money to get it done!
* (wardi) moar cla discussion (only if there is time). Ian talked to devs at open contracting. They had seen CKAN but thought it was way too complicated and used Django instead. There wasn't a lot of compelling reasons. This adds danger to CKAN as a project. That'll give competitors the advantage. The copyright assignment bits are the dangerous bits. Was the lawyer's concern about copyright assignment? Copyright is not a very good open source citizen thing to do. The lawyer said this is the most legally defensible position. It is what others are using. It's not balanced, OKF has more rights than everyone else. Copyright assignment vs licencing. In a CLA, you give license, not give copyright. The difference is whether you actually assign copyright.

If there's a chance of someone going to pay to relicense CKAN, it's enough money to rewrite the whole thing. Ira is fairly happy as long as we have some clarity. Ira will look at DCO and see if it meets the things that Ira was worried about. Recommended reading: https://github.com/ckan/cla/issues/2. It's important to capture the questions and motivations of the CLA.

### Meeting 2014-04-15

<dl><dt>Chair</dt><dd>Nigel
</dd><dt>Notes</dt><dd>Everyone
</dd></dl>

[Pull Requests (32 open)](https://github.com/ckan/ckan/pulls?direction=desc&page=1&sort=updated&state=open)

* [#1641](https://github.com/ckan/ckan/issues/1641) resource_create should break when called without URL (vitorbapista)
* [#1644](https://github.com/ckan/ckan/issues/1644) - add xlsx tsv to datapusher defaults (joet)
* [#1617](https://github.com/ckan/ckan/issues/1617) - detached instance error (seanh)

[Issues (205 open)](https://github.com/okfn/ckan/issues?state=open)

* [#1646](https://github.com/ckan/ckan/issues/1646) - nigelb will reply
* [#1645](https://github.com/ckan/ckan/issues/1645) - should be part of a larger discussion about the api, is it consistent with package_show, user_list, etc. The count of the number of packages should be consistent as well, and not clash with another field in another api call - wardi
* [#1643](https://github.com/ckan/ckan/issues/1643) - seanh

General Questions:
* (amercader) Meeting notes to wiki: Tricky, as no easy way to export to Markdown. Tried [this](https://github.com/mangini/gdocs2md/blob/master/converttomarkdown.gapps) but not great, as issues #xxx are translated as [headings](https://github.com/ckan/ckan/wiki/zzTest-Meeting-Notes). Perhaps Etherpad allows export to Markdown? - (generally agreed)

### Older meeting notes

https://docs.google.com/document/d/1MRNmhqBthZILBF8oG1NkwmyofRfOXr3NRJA1CCuHVD4/pub