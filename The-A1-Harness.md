This harness run sequentially run over 90 iCalendar test cases in a repository of `*.ics` files. It asserts 10 different error codes present in the CIS\*2750 project:

* `OK` is returned when there is no problem in parsing the file. This code is mutually exclusive of all others.
* `INV_FILE` is returned when opening the file fails. This can occur when
  * the `filename` argument doesn't end in `.ics` (`BadfileName.txt`, `BadFileName2.ical`, `BadFileName3.icss`)
  * the `filename` argument is an empty string or is `NULL`
  * the file contains bad line endings—i.e. `\n` terminators instead of `\r\n` (`InvalidLineEndings.ics`)
  * the file does not exist
  * the file lacks an ending `\r\n` (`INV_FILE-missingendCRLF.ics`)
* `INV_CAL` is returned when the file can be opened, but the outermost [scope](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) (`Calendar`) is invalid. This can occur when
  * an attempt to enter a deeper scope (i.e. `Event`) is not made (`BadLine.ics`, `MissingOpeningTag.ics`, `MissingOpeningTag2.ics`, `MissingOpeningTag3.ics`)
  * an attempt to enter a different scope is incorrectly [signaled](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) (`INV_CAL-wrongendtag.ics`, `MissingEndCalendar.ics`)
  * there are 0 `Event`s in the `Calendar` (`MissingEvent.ics`, `MissingEvent2.ics`)
  * there is no [product ID](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) in the `Calendar` (`MissingPRODID.ics`, `MissingPRODID2.ics`)
  * there is no [version](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) in the `Calendar` (`MissingVER.ics`)
* `INV_VER` is returned when the version exists, but is malformed. This may occur when
  * the version [content line](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) exists, but its [property value](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) doesn't—i.e. `VERSION:` instead of `VERSION:2.0` (`NullVersion.ics`, `INV_VERSION2.ics`)
  * the version does not correspond to a number that can be parsed (`INV_VERSION1.ics`, `MalformedVersion1.ics`, `MalformedVersion2.ics`)
* `DUP_VER` is returned when there are multiple content lines containing the version (`DupVersion1.ics`, `DupVersion2.ics`, `DupVersion3.ics`, `JJDupVersion.ics`)
* `INV_PRODID` is returned when the product ID exists, but is malformed. This can occur when
  * the product ID content line exists, but the product ID doesn't—i.e. `PRODID:` instead of `PRODID:FOOBARBAZ` (`NullPRODID1.ics`, `NullPRODID2.ics`, `NullPRODID3.ics`)
* `DUP_PRODID` is returned when there are multiple content lines containing the product ID (`DupPRODID1.ics`, `DupPRODID2.ics`, `DupPRODID3.ics`, `JJDupPRODID.ics`)
* `INV_EVENT` is returned when there is an inconsistency in the `Event` scope but not the `Alarm` scope. This occurs when
  * the [UID](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary) content line exists, but its property value doesn't (tbd)
* `` is returned when
* `` is returned when