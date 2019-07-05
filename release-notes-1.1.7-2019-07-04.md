## v1.1.7

**milestone**: [v1.1.7](https://api.github.com/repos/BCDA-APS/apstools/milestones/8)

section | number
-----  |  -----
New Tags |  2
Pull Requests |  13
Issues |  19
Commits |  87

### Tags

* [4563abd](https://github.com/BCDA-APS/apstools/commit/4563abd4f2f3c125ccc14f0ca8ed0c8e8a29bb85) 1.1.7
* [d90248f](https://github.com/BCDA-APS/apstools/commit/d90248fd25c64afce50c8fe87e26753d5e96063c) 1.1.7rc1

### Pull Requests

* [#160](https://github.com/BCDA-APS/apstools/pull/160) (merged) run a command list text or Excel file 
* [#162](https://github.com/BCDA-APS/apstools/pull/162) (merged) addDeviceDataAsStream
* [#164](https://github.com/BCDA-APS/apstools/pull/164) (merged) resolve two LGTM similar code alerts due to versioneer
* [#165](https://github.com/BCDA-APS/apstools/pull/165) (merged) test LGTM
* [#167](https://github.com/BCDA-APS/apstools/pull/167) (merged) ophyd Device.read() results as pyRestTable.Table()
* [#169](https://github.com/BCDA-APS/apstools/pull/169) (merged) migrate SPEC config file to ophyd setup
* [#171](https://github.com/BCDA-APS/apstools/pull/171) (merged) run command list from text file or Excel spreadsheet
* [#179](https://github.com/BCDA-APS/apstools/pull/179) (merged) resolve LGTM alerts
* [#181](https://github.com/BCDA-APS/apstools/pull/181) (merged) get_lim(0) should return None
* [#182](https://github.com/BCDA-APS/apstools/pull/182) (merged) database for unit tests
* [#184](https://github.com/BCDA-APS/apstools/pull/184) (merged) document `run_command_file`
* [#186](https://github.com/BCDA-APS/apstools/pull/186) (closed) access local redefinition of execute_command_list()
* [#187](https://github.com/BCDA-APS/apstools/pull/187) (merged) access local redefinition of execute_command_list()

### Issues

* [#158](https://github.com/BCDA-APS/apstools/issues/158) run a list of samples from a text file 
* [#159](https://github.com/BCDA-APS/apstools/issues/159) raises XLRDError is problematic
* [#161](https://github.com/BCDA-APS/apstools/issues/161) add addDeviceDataAsStream() from USAXS
* [#163](https://github.com/BCDA-APS/apstools/issues/163) resolve LGTM alerts
* [#166](https://github.com/BCDA-APS/apstools/issues/166) show device read() results in a table
* [#168](https://github.com/BCDA-APS/apstools/issues/168) read SPEC config file and convert to ophyd setup commands
* [#170](https://github.com/BCDA-APS/apstools/issues/170) travis-ci fails: cannot import name 'schema_validators'
* [#172](https://github.com/BCDA-APS/apstools/issues/172) increase "code coverage"
* [#173](https://github.com/BCDA-APS/apstools/issues/173) add coveralls badge
* [#174](https://github.com/BCDA-APS/apstools/issues/174) LGTM alert: Non-iterator used in for-loop.
* [#175](https://github.com/BCDA-APS/apstools/issues/175) avoid cyclic import
* [#176](https://github.com/BCDA-APS/apstools/issues/176) LGTM alerts
* [#177](https://github.com/BCDA-APS/apstools/issues/177) add database for unit test
* [#178](https://github.com/BCDA-APS/apstools/issues/178) document command list from text file or Excel spreadsheet
* [#180](https://github.com/BCDA-APS/apstools/issues/180) EpicsMotorLimitsMixin get_lim(0) should return None
* [#183](https://github.com/BCDA-APS/apstools/issues/183) UnicodeDecodeError: during apstools.utils.json_import(file)
* [#185](https://github.com/BCDA-APS/apstools/issues/185) execute_command_list not seen when rewritten locally
* [#188](https://github.com/BCDA-APS/apstools/issues/188) ValidationError during RE(run_command_file("sample_example.txt"))
* [#189](https://github.com/BCDA-APS/apstools/issues/189) DOCS build error on RTD

### Commits

* [806ed77](https://github.com/BCDA-APS/apstools/commit/806ed77687b1a0c258f91140049ddab5c46e76da) create a publish.sh script
* [ff82eb9](https://github.com/BCDA-APS/apstools/commit/ff82eb96b22d1ddc46c0d4587ed8cf8c01e22272) DOC
* [c3a7ddc](https://github.com/BCDA-APS/apstools/commit/c3a7ddc5693ea28e498e365b6f8a6eba4998484c) DOC
* [1a9a39a](https://github.com/BCDA-APS/apstools/commit/1a9a39ad92d84b6d8bfab8ae34c837fd5f22eb15) fixes #159
* [6d75f96](https://github.com/BCDA-APS/apstools/commit/6d75f964f57e1ab7384b6b5138b7a994160c7037) fixes #161
* [2dd4fa6](https://github.com/BCDA-APS/apstools/commit/2dd4fa67830136b3b8c2e3da9e995ac9db6600c0) MNT #161 indentation
* [048dae0](https://github.com/BCDA-APS/apstools/commit/048dae01d69e12b01458e107aef5dcfe965870f3) fixes #163
* [2ed6353](https://github.com/BCDA-APS/apstools/commit/2ed63532a300459badf0f27c6423cb37ade08352) Merge pull request #162 from BCDA-APS/addDeviceDataAsStream-161prjemian-patch-1
* [fe8cfa1](https://github.com/BCDA-APS/apstools/commit/fe8cfa175e826da72086c7f612ef184b8e33c1d7) fixes #163 LGTM alerts for similar code from versioneer
* [abf42db](https://github.com/BCDA-APS/apstools/commit/abf42dbb31cef3d09d4fa443c638bea9933e7fee) Merge pull request #160 from BCDA-APS/command-list-158
* [2ccbe28](https://github.com/BCDA-APS/apstools/commit/2ccbe28a36dcfcbc8acaee88d616e052fa5c5f7e) test LGTM
* [f46f5af](https://github.com/BCDA-APS/apstools/commit/f46f5af4f80e9a57e2344670162b5788890a9b80) ENH #166
* [554f5ce](https://github.com/BCDA-APS/apstools/commit/554f5ce0a55a1fa35a4b08c30776983ede2c9164) Merge pull request #165 from BCDA-APS/test-LGTM
* [32ff86b](https://github.com/BCDA-APS/apstools/commit/32ff86bae2911f6cc2df83ce2f5b83d48621e398) Merge pull request #167 from BCDA-APS/device-read-table-166
* [88e8d92](https://github.com/BCDA-APS/apstools/commit/88e8d92ec22cf34f8be3900c41f427f25ab5fe81) DOC
* [edea708](https://github.com/BCDA-APS/apstools/commit/edea7088923b248632a2959f7c350ff6ad503ac3) MNT #168
* [306f3fd](https://github.com/BCDA-APS/apstools/commit/306f3fd61ad6960b054c91af489b4229b4e60a6c) fixes #168
* [065c921](https://github.com/BCDA-APS/apstools/commit/065c921952d2a4b5106351d559ac22a6d5f842b4) MNT #168
* [4da11d7](https://github.com/BCDA-APS/apstools/commit/4da11d7b6a272c575c921a1e4dd7ac5afa9e7237) BUG #170
* [91f8605](https://github.com/BCDA-APS/apstools/commit/91f8605581f57907778d66532a44604ff35aad34) attrs : (indirect) requirement
* [781eab4](https://github.com/BCDA-APS/apstools/commit/781eab4dfea3f2c240eca63b8473cb2b3a01950e) Merge pull request #169 from BCDA-APS/migration_168
* [eeb2e4e](https://github.com/BCDA-APS/apstools/commit/eeb2e4e8e06fd67bf7aa225ab193a4f4e341934a) DOC
* [736ac7b](https://github.com/BCDA-APS/apstools/commit/736ac7b3131b1c340fe62b0df88d0cd56cfc0071) DOC not enough *new* content to increment  minor version
* [e48985c](https://github.com/BCDA-APS/apstools/commit/e48985c63589bfbcf905bb5214c974e18295e972) ADD #158 bring from USAXS
* [a0a9a3c](https://github.com/BCDA-APS/apstools/commit/a0a9a3c8e54307ca3ba0abceeba4d9612212f39c) ENH fixes #173
* [ee18bf2](https://github.com/BCDA-APS/apstools/commit/ee18bf21011374aa13f495743e6d0ce73c462af8) MNT #158 LGTM alerted this cyclic import
* [e555da1](https://github.com/BCDA-APS/apstools/commit/e555da18d0427d780aad4c99ae0b053d81632a40) DOC
* [7f38c28](https://github.com/BCDA-APS/apstools/commit/7f38c28aae377889e0824313c738444e31c4920c) DOC
* [eac841c](https://github.com/BCDA-APS/apstools/commit/eac841c73c1da5cc5627e798a69db27c66f5746c) fixes #174
* [08921e4](https://github.com/BCDA-APS/apstools/commit/08921e4982f9fc0eb458ce65d5a17dc207779006) fixes #175
* [8da88db](https://github.com/BCDA-APS/apstools/commit/8da88db5a76959326ef4a8da17e8bfa0b6940c3e) DOC #175
* [5594b2a](https://github.com/BCDA-APS/apstools/commit/5594b2a7d0bb368606c579bf7854e1789d4f2991) MNT #158
* [2d8cfe1](https://github.com/BCDA-APS/apstools/commit/2d8cfe1bc060baf2b9fc3a03465399ae49c3f3f0) MNT #175
* [4af00a0](https://github.com/BCDA-APS/apstools/commit/4af00a0016c092369bb433604c4794c150553978) MNT #176
* [25fcde3](https://github.com/BCDA-APS/apstools/commit/25fcde34146d65c06ab28e7aae06441b9e2ef353) fixes #175
* [534dfd6](https://github.com/BCDA-APS/apstools/commit/534dfd687c9e4901159c8fa88ba6ab7f92a1bff9) MNT #158 option to show more details
* [f188ef7](https://github.com/BCDA-APS/apstools/commit/f188ef70f4f219845320e32b57efd85bd4fffbc7) MNT #158 rename test
* [5343a82](https://github.com/BCDA-APS/apstools/commit/5343a82369ca38c9eb674460f7c29ba97a7f07b8) TST #172
* [9d20957](https://github.com/BCDA-APS/apstools/commit/9d2095776b4f4933a0836ac89c899903f1a4d61c) TST #172 generalize exception
* [b72ff33](https://github.com/BCDA-APS/apstools/commit/b72ff33ba2f0f7ba12728b7c19a9d7b5cef2659e) MNT #158 read entire line
* [de3296c](https://github.com/BCDA-APS/apstools/commit/de3296c638d666b49f717add21207cd42fb04d32) TST #172 add new test code
* [03575b2](https://github.com/BCDA-APS/apstools/commit/03575b2ae2c25412e05ae5d60b97e86fa5d5f816) TST #172 copy example actions from USAXS
* [29e4aec](https://github.com/BCDA-APS/apstools/commit/29e4aec179825a87c4cc1bc261a728e13cb790f2) TST #172 raise with message
* [a0bfa6f](https://github.com/BCDA-APS/apstools/commit/a0bfa6f4c45737cbd2aaed1f1ec970d83d59739d) TST #172 all new command list tests pass
* [4fe01e5](https://github.com/BCDA-APS/apstools/commit/4fe01e5ff3aa898c3502215f1c9851657c44771f) TST #172 code not needed now
* [603a909](https://github.com/BCDA-APS/apstools/commit/603a9095c065f7ac9b338aa211a13cce22513e00) TST #172 also show raw command list
* [3051b04](https://github.com/BCDA-APS/apstools/commit/3051b045216e1e068d0547f793528f15b0ae4e7e) TST #172 start to test utils
* [784879b](https://github.com/BCDA-APS/apstools/commit/784879b599bf99b5fbe1bb5444d08e1b99c88884) Merge pull request #171 from BCDA-APS/run_command_list-158
* [06c11c5](https://github.com/BCDA-APS/apstools/commit/06c11c5b795db72a98bf6ad566c4d01edaec3a12) DOC plan next release date July 1 or before
* [6ff404c](https://github.com/BCDA-APS/apstools/commit/6ff404c37805c975bf7c8f5cbe142b75f56fb7f4) DOC
* [83bf9d0](https://github.com/BCDA-APS/apstools/commit/83bf9d00e01ee6ee26c52a1c79c18dc006763adf) MNT #176
* [7c47e6d](https://github.com/BCDA-APS/apstools/commit/7c47e6d21cbe7093c4e00cafda376fd999ea5c3e) MNT #176
* [6741b23](https://github.com/BCDA-APS/apstools/commit/6741b238fb7f709171064f942a58193c0cf943b6) Merge pull request #179 from BCDA-APS/LGTM-176
* [68a1018](https://github.com/BCDA-APS/apstools/commit/68a101838ebb9708565c143bf41392c68a3409c9) get_lim(0) should return None
* [046fbb2](https://github.com/BCDA-APS/apstools/commit/046fbb29a4f1ab97479f5bb4688342ba84d41ea3) Merge pull request #181 from BCDA-APS/EpicsMotorLimitsMixin-180
* [1142a67](https://github.com/BCDA-APS/apstools/commit/1142a67533be21500560ecd6f3f0b548001ac130) DOC #177
* [2f1d76d](https://github.com/BCDA-APS/apstools/commit/2f1d76d9d8fdc92ddd417942959906ff08f61c35) DOC #177
* [fca7052](https://github.com/BCDA-APS/apstools/commit/fca70525d92772db9ab3f7db65f5c416c664bb71) ENH #177 add test database
* [d21270f](https://github.com/BCDA-APS/apstools/commit/d21270fa4c983853deab7ac0ceb3212555482381) MNT #177 add into unit test
* [b673f60](https://github.com/BCDA-APS/apstools/commit/b673f600e91637e6102536dd324ba37d30271a55) BUG #177 paths
* [d57b389](https://github.com/BCDA-APS/apstools/commit/d57b3897dbef2b99c1eaaa085814d5b1f3d911fb) TST #172
* [9452b2a](https://github.com/BCDA-APS/apstools/commit/9452b2af38c38ced18b0c1cc3636c208474e070b) TST #172
* [9b4161d](https://github.com/BCDA-APS/apstools/commit/9b4161d3cbe6273c1604024999fbedc29cc5c924) TST #172
* [a08f8e7](https://github.com/BCDA-APS/apstools/commit/a08f8e7b496d74b0e967071b8b23db3a8e803d8a) MNT #172
* [f589b37](https://github.com/BCDA-APS/apstools/commit/f589b37ae014b91962e61f25fd8cbf77a3ba409d) Merge pull request #182 from BCDA-APS/177-test-database
* [a2a044d](https://github.com/BCDA-APS/apstools/commit/a2a044d2414bf2bcec98d0f968411951c40ec7b0) TST #172
* [2d6f889](https://github.com/BCDA-APS/apstools/commit/2d6f8896f2dcfa1ab0ab4680f445c38b3ece4d5f) DOC #178 re-organize current examples
* [536b6a8](https://github.com/BCDA-APS/apstools/commit/536b6a8f580680a2bb06ae8860e24ab6af4e0d31) DOC #178 re-org finished
* [2465f32](https://github.com/BCDA-APS/apstools/commit/2465f32d04adb6b2bd7aa64a070acc6888c070fe) DOC #178 re-org synApps, too
* [f92f2da](https://github.com/BCDA-APS/apstools/commit/f92f2da1ac3cb0f23f311534b50833a31458dee4) DOC #178 re-org applications docs, too
* [5507ec2](https://github.com/BCDA-APS/apstools/commit/5507ec2d3cbacc6c31f850480943a607af8f37e1) DOC #178 cross-references
* [9b6a2cd](https://github.com/BCDA-APS/apstools/commit/9b6a2cdfa42122f8f6f78deb0f9f8b461a227764) DOC #90.  Deprecate now. Mark for future removal.
* [625f91e](https://github.com/BCDA-APS/apstools/commit/625f91e465600326d174f7c8b52111bf18030550) DOC #178 re-org the API docs, too
* [2a765fb](https://github.com/BCDA-APS/apstools/commit/2a765fb5eb8b0d25b33611c57bce7fd21ad95bed) DOC #178 consistency
* [3a8c035](https://github.com/BCDA-APS/apstools/commit/3a8c035726805b2e9a1e63a6645ccebc2f6684bb) DOC #178 readability
* [320d327](https://github.com/BCDA-APS/apstools/commit/320d3273634c5b625985998d25692353031737c6) DOC #178 w-i-p
* [1ee49dd](https://github.com/BCDA-APS/apstools/commit/1ee49dd6557dc8b3da920120b51726102fd13b3c) DOC #178
* [28270bb](https://github.com/BCDA-APS/apstools/commit/28270bbd05fbd9fdaf0468fdd99231e96ae6c44e) DOC #178
* [fb75266](https://github.com/BCDA-APS/apstools/commit/fb75266cf2213f2a7a107ba309621afa139ba787) MNT #185 allow user to register new handler
* [4338769](https://github.com/BCDA-APS/apstools/commit/433876908115ef7fa0c0bdd21b6d65e483444cbe) MNT #185 consistency
* [cc11758](https://github.com/BCDA-APS/apstools/commit/cc117588ff3bfcb962ccfb91aeb63efe433ab575) Merge pull request #187 from BCDA-APS/185-command-file
* [dab7989](https://github.com/BCDA-APS/apstools/commit/dab7989e297a68465a84f395250f0abbcc699213) DOC #178 almost done
* [e983abc](https://github.com/BCDA-APS/apstools/commit/e983abc180dd44d9c60c3f1cf0d06e137737406f) DOC #178 show output from RE()
* [c483359](https://github.com/BCDA-APS/apstools/commit/c483359ff3c27453c6ec7f39a53ece0f0e88e481) Merge pull request #184 from BCDA-APS/178-docs
* [b1fbda4](https://github.com/BCDA-APS/apstools/commit/b1fbda4de42e04c9e4ac8990de7073331f582a6a) DOC #189
* [d90248f](https://github.com/BCDA-APS/apstools/commit/d90248fd25c64afce50c8fe87e26753d5e96063c) DOC #189 explicit lexers
* [4563abd](https://github.com/BCDA-APS/apstools/commit/4563abd4f2f3c125ccc14f0ca8ed0c8e8a29bb85) prepare to tag next release 1.1.7

