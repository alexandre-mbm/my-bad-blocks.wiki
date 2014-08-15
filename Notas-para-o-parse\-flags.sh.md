**From an Ashampoo HDD Control 2 website**<br/>
`HDD Control > Overview > Monitoring > SMART > SMART Values (RAW)`<br/>
http://hddcontrol.helpmax.net/en/overview/monitoring/smart/smart-values-raw/

More legends in the **Appendix A** of http://www.pctestpro.com/disktest/SMART.pdf

- Pre-failure warranty attribute (PW)<br/>
  indicates a pre-failure condition (caused by exceeded threshold)<br/>
  where imminent loss of data is being predicted

- Online collection attribute (OC)<br/>
  indicates that the value of this attribute is calculated during Online test

- Performance attribute (PE)<br/>
  indicates degradation of performance caused by usage or age of a drive

- Error rate attribute (ER)<br/>
  indicates that attribute measure frequency of errors

- Error count attribute (EC)<br/>
  indicates that attribute is a counter of events

- Self-preserving attribute (SP)<br/>
  indicates that attribute is automatically preservable and<br/>
  restored each time when performing S.M.A.R.T. tests 

Or http://www.otwesten.de/drivesitter/help/intro/data.htm

- **W**, Warranty: Indicates attributes that are considered to be life critical for<br/>
      the HDD and covered by the drive warranty. If a S.M.A.R.T. attribute<br/>
      with the warranty flag set exceeds its corresponding threshold and the<br/>
      drive is still within the guarantee period, the manufacturer will most<br/>
      likely replace the drive.

- **P**, Performance: Indicates attributes that represent a performance measure.<br/>
      Performance attributes are generally not considered to be life critical<br/>
      in the eyes of the manufacturer. In one or another case, you might<br/>
      think different.

- **R**, error Rate: Indicates attributes that represent an error rate.

- **C**, Count of occurrences: Indicates attributes that represent the number of<br/>
      occurrences.

- **O**, Online test: If set, indicates that the attribute is only updated by an<br/>
      on-line test. If cleared, the attribute is only updated by an off-line<br/>
      test.

- **S**, Self preserving: Indicates attributes that can be collected or saved even<br/>
      if the S.M.A.R.T. function of the HDD is disabled.

Idea for GUI: https://code.google.com/p/hddguardian/wiki/smart_attributes<br/>
&nbsp;&nbsp;&nbsp;(for the GSmartControl or the Ubuntu's utility Disks)<br/>
<br/>
      See also this graphics: http://www.silentpcreview.com/forums/viewtopic.php?p=495407&sid=056a01fd25fb294f1311d3407de