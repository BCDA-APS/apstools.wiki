## 1.5.0

* **date/time**: 2021-04-02 15:54:02.416191
* **release**: [1.4.1](https://github.com/BCDA-APS/apstools/releases/tag/1.4.1)
* **documentation**: https://apstools.readthedocs.io
* **milestone**: [1.5.0](https://api.github.com/repos/BCDA-APS/apstools/milestones/38)

section | quantity
-----  |  -----
[New Tags](#tags) | 3
[Pull Requests](#pull-requests) | 7
[Issues](#issues) | 10
[Commits](#commits) | 60

### Tags

tag | date | commit
-----  |  -----  |  -----
[1.5.0rc2](https://github.com/BCDA-APS/apstools/releases/tag/1.5.0rc2) | 2021-04-02 | [485dec9](https://github.com/BCDA-APS/apstools/commit/485dec941a1d08038df351c3cd9dadad7b4ae135)
[1.5.0rc1](https://github.com/BCDA-APS/apstools/releases/tag/1.5.0rc1) | 2021-04-02 | [b21080f](https://github.com/BCDA-APS/apstools/commit/b21080f6c3f6f69a78f20713f334be6380ecf51a)
[1.5.0](https://github.com/BCDA-APS/apstools/releases/tag/1.5.0) | 2021-04-02 | [97b5239](https://github.com/BCDA-APS/apstools/commit/97b52397e089a1d222bea6304592e24a78ac5921)

### Pull Requests

pull request | date | state | title
-----  |  -----  |  -----  |  -----
[#510](https://github.com/BCDA-APS/apstools/pull/510) | 2021-04-02 | merged | findpv() and findname() should not raise exceptions
[#506](https://github.com/BCDA-APS/apstools/pull/506) | 2021-03-24 | merged | spec2ophyd: additional directive to handle
[#505](https://github.com/BCDA-APS/apstools/pull/505) | 2021-03-24 | merged | remove hklpy requirement to resolve installation problems
[#504](https://github.com/BCDA-APS/apstools/pull/504) | 2021-03-24 | merged | overhaul of listruns() using pandas
[#503](https://github.com/BCDA-APS/apstools/pull/503) | 2021-03-22 | merged | switch unit tests to use msgpack-backed test data suites
[#501](https://github.com/BCDA-APS/apstools/pull/501) | 2021-03-22 | merged | listruns() sorted by descending date/time column
[#497](https://github.com/BCDA-APS/apstools/pull/497) | 2021-04-01 | merged | add findpv(PVNAME) utility function

### Issues

issue | date | title
-----  |  -----  |  -----
[#512](https://github.com/BCDA-APS/apstools/issues/512) | 2021-04-02 | listruns(tablefmt="table") output is raw, should be printed
[#511](https://github.com/BCDA-APS/apstools/issues/511) | 2021-04-02 | rename: findname->findbyname, findpv->findbypv
[#509](https://github.com/BCDA-APS/apstools/issues/509) | 2021-04-02 | findpv() can raise exceptions
[#496](https://github.com/BCDA-APS/apstools/issues/496) | 2021-04-01 | What ophyd signal uses this EPICS PV?
[#500](https://github.com/BCDA-APS/apstools/issues/500) | 2021-03-24 | listruns() sort: improvements
[#495](https://github.com/BCDA-APS/apstools/issues/495) | 2021-03-24 | Problem installing apstools
[#499](https://github.com/BCDA-APS/apstools/issues/499) | 2021-03-24 | spec2ophyd fails on config files from 17BM
[#479](https://github.com/BCDA-APS/apstools/issues/479) | 2021-03-22 | Deprecate json_import and json_export and switch testing to databroker-pack
[#498](https://github.com/BCDA-APS/apstools/issues/498) | 2021-03-22 | listruns() should sort by start time by default
[#489](https://github.com/BCDA-APS/apstools/issues/489) | 2021-01-22 | Request for common device support

### Commits

commit | date | message
-----  |  -----  |  -----
[97b5239](https://github.com/BCDA-APS/apstools/commit/97b52397e089a1d222bea6304592e24a78ac5921) | 2021-04-02 | DOC for release 1.5.0
[485dec9](https://github.com/BCDA-APS/apstools/commit/485dec941a1d08038df351c3cd9dadad7b4ae135) | 2021-04-02 | DOC future plans
[eac81bb](https://github.com/BCDA-APS/apstools/commit/eac81bb73a6b5efa8a669d39d26ea508d7e5d322) | 2021-04-02 | fix #512
[b21080f](https://github.com/BCDA-APS/apstools/commit/b21080f6c3f6f69a78f20713f334be6380ecf51a) | 2021-04-02 | DOC changes for 1.5.0 release
[715069f](https://github.com/BCDA-APS/apstools/commit/715069f3e5e6b61dbeeee2dccb1657e363f6192f) | 2021-04-02 | fix #511
[b2b31d1](https://github.com/BCDA-APS/apstools/commit/b2b31d178802316ee3bd2ca43b5580e9eb75510e) | 2021-04-02 | Merge pull request #510 from BCDA-APS/509-findpv-exceptions
[06aa373](https://github.com/BCDA-APS/apstools/commit/06aa37372278e5b6111938f896daa5e2fe23f086) | 2021-04-02 | TST #509 make easier to set IOC prefixes
[8b475b1](https://github.com/BCDA-APS/apstools/commit/8b475b17d2e46f1023ee954abd7d72a89bd45c40) | 2021-04-02 | MNT #509 log exception but continue
[6c00530](https://github.com/BCDA-APS/apstools/commit/6c00530073003a5cc8ca558267c4f9639be85da6) | 2021-04-01 | Merge pull request #497 from BCDA-APS/496_find_EPICS_PV
[07517dd](https://github.com/BCDA-APS/apstools/commit/07517ddd82324f9577280e77a46bde1cf1341946) | 2021-04-01 | BUG #496 typo
[4849de3](https://github.com/BCDA-APS/apstools/commit/4849de30c158c99e532374455da85e0103c93697) | 2021-03-31 | TST #497
[d054ec0](https://github.com/BCDA-APS/apstools/commit/d054ec079a0d5a8c0ab27a26f3f625cce1bcfa6a) | 2021-03-31 | Merge branch 'main' into 496_find_EPICS_PV
[17b7731](https://github.com/BCDA-APS/apstools/commit/17b7731e56d3bb342b8fecd21065e99f24b301f7) | 2021-03-31 | MNT #496 refactor common code
[17d527f](https://github.com/BCDA-APS/apstools/commit/17d527ff3571c3e5a3fea7d8cf0760937061fb7f) | 2021-03-31 | CI #497 flake8 compliance
[2971620](https://github.com/BCDA-APS/apstools/commit/2971620b7928e152bba03d2ec02dfed2a23f537e) | 2021-03-31 | TST #496
[f40825b](https://github.com/BCDA-APS/apstools/commit/f40825b2ff7a337ca9dbd05f55581bdffcc65575) | 2021-03-31 | ENH #496 add utils.findname()
[6f3fd5f](https://github.com/BCDA-APS/apstools/commit/6f3fd5fcfba5871587e7bde3471023231a0a05dc) | 2021-03-31 | MNT #509 try to find the problem
[2cbc053](https://github.com/BCDA-APS/apstools/commit/2cbc053586b6305f9fd20e04864c511b953d6119) | 2021-03-31 | MNT #509 wrap with try..except, log, and move on
[de0413f](https://github.com/BCDA-APS/apstools/commit/de0413f98775006228fddbb63235927c2316964a) | 2021-03-24 | TST #496
[eb4eb07](https://github.com/BCDA-APS/apstools/commit/eb4eb07d3576b816eb43ad0adab5415e5f8bf732) | 2021-03-24 | MNT #496 enable testing
[9323f49](https://github.com/BCDA-APS/apstools/commit/9323f498f2f8d4884102f65d79b8f09ed7e82a5d) | 2021-03-24 | WIP #496 debug
[79d8ee3](https://github.com/BCDA-APS/apstools/commit/79d8ee3eaf41e622284a1ed2e88552e7761a8e72) | 2021-03-24 | CI #496: import ophyd only once
[f546649](https://github.com/BCDA-APS/apstools/commit/f54664900c2dbc6572ab644a01fb5a100f0fd2ce) | 2021-03-24 | Merge pull request #504 from BCDA-APS/500-ListRuns-class
[a94f184](https://github.com/BCDA-APS/apstools/commit/a94f1845940d178ff98725e162c16740ce7c9b34) | 2021-03-24 | MNT #504 per review, optimize the search
[637db78](https://github.com/BCDA-APS/apstools/commit/637db7850af978bc14da629536ac5d8615723ce9) | 2021-03-24 | Merge pull request #505 from BCDA-APS/495-hklpy-requirement
[d13708a](https://github.com/BCDA-APS/apstools/commit/d13708abab0519dc9c69dacf03dfa7e94f016e4c) | 2021-03-24 | Merge pull request #506 from BCDA-APS/499-s2o-novelties
[be8738b](https://github.com/BCDA-APS/apstools/commit/be8738bd66fbbb9cca913d762071adff6d9dd8e3) | 2021-03-24 | MNT #499 discard
[1ca370b](https://github.com/BCDA-APS/apstools/commit/1ca370bb6d77f546c3740f49db94bf872effcb61) | 2021-03-24 | MNT #499 define the undefined
[20ad8b9](https://github.com/BCDA-APS/apstools/commit/20ad8b9f5797d4088c4f5dfe90cf341f7b7655d7) | 2021-03-24 | TST #499 unit test code
[41b3512](https://github.com/BCDA-APS/apstools/commit/41b351236de6281b49f0b0a7438fba0047289b7f) | 2021-03-24 | MNT #499 handle additional MAC_MOT parameters
[e30a300](https://github.com/BCDA-APS/apstools/commit/e30a3005c09b2d5ab3c2e23f5917a4b9617db2d4) | 2021-03-23 | DOC #499
[4c3bcbe](https://github.com/BCDA-APS/apstools/commit/4c3bcbe5303e4318aa7ee9d3f9e385a4754cd548) | 2021-03-23 | WIP #499
[cf314c3](https://github.com/BCDA-APS/apstools/commit/cf314c34c32937e754d92b1839588219d8300ddc) | 2021-03-23 | WIP #499
[f57d796](https://github.com/BCDA-APS/apstools/commit/f57d79623302a4629c1ad77e646344da72aa7f6e) | 2021-03-23 | BUG #495 remove hklpy requirement
[5e7c378](https://github.com/BCDA-APS/apstools/commit/5e7c3780835f99961f30d077f7182f6c64809274) | 2021-03-22 | CI #504 cosemtic white space removal
[f9e5a62](https://github.com/BCDA-APS/apstools/commit/f9e5a621de7ecd972f95d09bf53512c21b6c1a8e) | 2021-03-22 | CI #504
[4844cc5](https://github.com/BCDA-APS/apstools/commit/4844cc5d76c7dd4d1bb1be522180721fd746f492) | 2021-03-22 | MNT #504 drop py3.6 support
[27b5073](https://github.com/BCDA-APS/apstools/commit/27b5073f6934123e16ab0a57f09fb60e556f96f1) | 2021-03-22 | CI #504 delete travis-ci config
[008915b](https://github.com/BCDA-APS/apstools/commit/008915bbabb8845a631982d8b7a2e551b6a9f526) | 2021-03-22 | CI #500
[44b25ca](https://github.com/BCDA-APS/apstools/commit/44b25caad019790755013540aa75720eff84aa28) | 2021-03-22 | ENH #500 overhaul of listruns() using pandas
[3e02431](https://github.com/BCDA-APS/apstools/commit/3e0243196f9340186f49ace619b4869f7c6abacf) | 2021-03-22 | Merge pull request #503 from BCDA-APS/479-databroker_pack
[99d3bfd](https://github.com/BCDA-APS/apstools/commit/99d3bfd6dc4185b402ef94d9090df66533122462) | 2021-03-22 | CI #479 requirements
[5cb42b0](https://github.com/BCDA-APS/apstools/commit/5cb42b012d9d07c99d64f96e01a90b2d9ad38fe2) | 2021-03-22 | CI #479 install tests data catalogs
[a840b80](https://github.com/BCDA-APS/apstools/commit/a840b80e08a19a51b444eb1d77e9612f12324125) | 2021-03-22 | MNT #479 #449 removed json-* from unit tests
[decdc6c](https://github.com/BCDA-APS/apstools/commit/decdc6c3162b799f7e18be79af0a7f92476c2657) | 2021-03-22 | MNT #479 #449 pytest using new test data files
[f93919c](https://github.com/BCDA-APS/apstools/commit/f93919c39ed89aefbf011dab1a1ff352720e095e) | 2021-03-22 | WIP #479 #447 refactoring to pytest
[6bcadc8](https://github.com/BCDA-APS/apstools/commit/6bcadc8c5a46ebd581cda31acf403ca0a9ac9ad0) | 2021-03-22 | TODO #479 Windows?
[c684450](https://github.com/BCDA-APS/apstools/commit/c68445050de1a26293892b6fa0fdc1bb40d7a993) | 2021-03-22 | ENH #479 support  databroker-unpack
[149ded6](https://github.com/BCDA-APS/apstools/commit/149ded683d9fc0c6c9e2e3d3d24c60afdae7a760) | 2021-03-22 | Merge pull request #501 from BCDA-APS/498-listruns-sorted
[0b3558f](https://github.com/BCDA-APS/apstools/commit/0b3558f7a38e220b0abca89f0434a1644f477032) | 2021-03-14 | RVU #498
[c06a033](https://github.com/BCDA-APS/apstools/commit/c06a0339988687617ca42e4324b23ffcae1495d1) | 2021-03-14 | CI #496
[68e1b5d](https://github.com/BCDA-APS/apstools/commit/68e1b5d3fdf31318dcf3dfe4472ff66550cd68aa) | 2021-03-14 | MNT #496 integrate into utils
[bdb7d42](https://github.com/BCDA-APS/apstools/commit/bdb7d422bc087f5dad525f2b8235991aa7f0ca24) | 2021-03-13 | CI  #501 flake8 & lint
[aafdd03](https://github.com/BCDA-APS/apstools/commit/aafdd03b9a69a2b968fa4c8b6e55656c87c5aa94) | 2021-03-13 | MNT #498 sort by start time
[56b7c0d](https://github.com/BCDA-APS/apstools/commit/56b7c0defe8c0fc6290097c4488bc393a4b15495) | 2021-03-13 | TST #498 unit test finds this same bug
[8247331](https://github.com/BCDA-APS/apstools/commit/82473312fd2cfd6fbbd019701290cdea2c02336d) | 2021-03-09 | BUG report to be filed
[1bbe47e](https://github.com/BCDA-APS/apstools/commit/1bbe47efa1a4ede0b19f8997932507212f2a79c2) | 2021-03-03 | MNT #496 make it a class
[09b13a7](https://github.com/BCDA-APS/apstools/commit/09b13a780aeb755789dca256162a78f65d4190e1) | 2021-03-02 | MNT #496
[b2a2666](https://github.com/BCDA-APS/apstools/commit/b2a2666def39eba3bb433707c7bb65f24361f7f1) | 2021-03-02 | WIP add new code
[0fa887e](https://github.com/BCDA-APS/apstools/commit/0fa887eddeb6ca0a98ceab2127754bf93598ad16) | 2021-02-22 | DOC
