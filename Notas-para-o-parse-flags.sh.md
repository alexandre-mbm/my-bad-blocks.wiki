**From an Ashampoo HDD Control 2 website**<br/>
`HDD Control > Overview > Monitoring > SMART > `[`SMART Values (RAW)`](http://hddcontrol.helpmax.net/en/overview/monitoring/smart/smart-values-raw/)

More legends in the _Appendix A_ of a [document about devices Kesender](http://www.pctestpro.com/disktest/SMART.pdf)

- Pre-failure warranty attribute, **PW**<br/>
  indicates a pre-failure condition (caused by exceeded threshold) where imminent loss of data is being predicted

- Online collection attribute, **OC**<br/>
  indicates that the value of this attribute is calculated during Online test

- Performance attribute, **PE**<br/>
  indicates degradation of performance caused by usage or age of a drive

- Error rate attribute, **ER**<br/>
  indicates that attribute measure frequency of errors

- Error count attribute, **EC**<br/>
  indicates that attribute is a counter of events

- Self-preserving attribute, **SP**<br/>
  indicates that attribute is automatically preservable and restored each time when performing S.M.A.R.T. tests 

Or "[Interpreting S.M.A.R.T. Data](http://www.otwesten.de/drivesitter/help/intro/data.htm)" by _DriveSitter_:

- **W**, Warranty<br/>
Indicates attributes that are considered to be life critical for the HDD and covered by the drive warranty. If a S.M.A.R.T. attribute with the warranty flag set exceeds its corresponding threshold and the drive is still within the guarantee period, the manufacturer will most likely replace the drive.

- **P**, Performance<br/>
Indicates attributes that represent a performance measure. Performance attributes are generally not considered to be life critical in the eyes of the manufacturer. In one or another case, you might think different.

- **R**, error Rate<br/>
Indicates attributes that represent an error rate.

- **C**, Count of occurrences<br/>
Indicates attributes that represent the number of occurrences.

- **O**, Online test<br/>
If set, indicates that the attribute is only updated by an on-line test. If cleared, the attribute is only updated by an off-line test.

- **S**, Self preserving<br/>
Indicates attributes that can be collected or saved even if the S.M.A.R.T. function of the HDD is disabled.

Idea for GUI: HDD Guardian's "[S.M.A.R.T. attributes](https://code.google.com/p/hddguardian/wiki/smart_attributes)" page. For the GSmartControl or the Ubuntu's utility Disks.

See also [this graphics](http://www.silentpcreview.com/forums/viewtopic.php?p=495407&sid=25165db5a264c587dc470eea24509f83#p495407):

![](http://files.wibla.net/oberon.wibla.net-smart_twa0_11-month.png)