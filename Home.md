* [Introduction](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/1.-Introduction)

* [Build Instruction](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/2.-Build-Instructions)

  * [System Requirements](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/2.-Build-Instructions#system-requirements)
  * [Files and Functions](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/2.-Build-Instructions#files-and-functions)
  * [Usage](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/2.-Build-Instructions#usage)
* [Update Logs](https://github.com/PrincetonUniversity/NG-Scope-5G/wiki/3.-Update-Logs)



## TODOs

There are some on-going plans for the near future:

* Try to decode RRC reconfiguration message, it's hard to do so because current srsRAN 5G UE code doesn't support MIMO PDSCH decoding.
* Test the tool with different bandwidth, SCS, and different duplexing modes (TDD and FDD), with the help of Amarisoft. If decoding the DCIs for more UEs takes longer time than one TTI, we need to add multi-thread DCI decoding functionality.
* Add carrier aggregation decoding function (multiple USRP to decode multiple cell towers that the UE is connected to).
