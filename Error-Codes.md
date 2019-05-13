Here is a list of sanctioned error codes in the project. Within the actual project code itself, it is referred to by the alias `ICalErrorCode`.

* `OK` is returned when there is no problem in parsing the file. This code is mutually exclusive of all others.
* `INV_FILE` is returned when opening the file fails. This can occur when
  * the `filename` argument doesn't end in `.ics` (`BadfileName.txt`, `BadFileName2.ical`, `BadFileName3.icss`)
  * the `filename` argument is an empty string or is `NULL`
  * the file contains bad line endings—i.e. `\n` terminators instead of `\r\n` (`InvalidLineEndings.ics`)
  * the file does not exist
  * the file lacks an ending `\r\n` (`INV_FILE-missingendCRLF.ics`)
* `INV_CAL` is returned when the file can be opened, but the outermost [scope](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#calendar) (`Calendar`) is invalid. This can occur when
  * an attempt to enter a deeper scope (i.e. `Event`) is not made or is incorrectly formed (`BadLine.ics`, `MissingOpeningTag.ics`, `MissingOpeningTag2.ics`, `MissingOpeningTag3.ics`)
  * an attempt to enter a different scope is incorrectly [signaled](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#signal) (`INV_CAL-wrongendtag.ics`, `MissingEndCalendar.ics`)
  * there are 0 `Event`s in the `Calendar` (`MissingEvent.ics`, `MissingEvent2.ics`)
  * there is no [product ID](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#product-id) in the `Calendar` (`MissingPRODID.ics`, `MissingPRODID2.ics`)
  * there is no [version](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#version) in the `Calendar` (`MissingVER.ics`)
* `INV_VER` is returned when the version exists, but is malformed. This may occur when
  * the version [content line](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#content-line) exists, but its [property value](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#property-value) doesn't—i.e. `VERSION:` instead of `VERSION:2.0` (`NullVersion.ics`, `INV_VERSION2.ics`)
  * the version does not correspond to a number that can be parsed (`INV_VERSION1.ics`, `MalformedVersion1.ics`, `MalformedVersion2.ics`)
* `DUP_VER` is returned when there are multiple content lines containing the version (`DupVersion1.ics`, `DupVersion2.ics`, `DupVersion3.ics`, `JJDupVersion.ics`)
* `INV_PRODID` is returned when the product ID exists, but is malformed. This can occur when
  * the product ID content line exists, but the product ID doesn't—i.e. `PRODID:` instead of `PRODID:FOOBARBAZ` (`NullPRODID1.ics`, `NullPRODID2.ics`, `NullPRODID3.ics`)
* `DUP_PRODID` is returned when there are multiple content lines containing the product ID (`DupPRODID1.ics`, `DupPRODID2.ics`, `DupPRODID3.ics`, `JJDupPRODID.ics`)
* `INV_EVENT` is returned when there is an inconsistency in the `Event` scope but not the `Alarm` scope. This occurs when
  * the [UID](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#uid) content line is missing (`MissingUID.ics`, `MissingUID2.ics`)
  * the UID content line exists, but its property value doesn't (`INV_EVENT-blankUID.ics`, `MissingUID.ics`, `MissingUID2.ics`, `MalformedUID.ics`)
  * a content line is malformed—i.e. lack of [delimiter colon](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#delimiter-colon) (`MALFORMEDTAG.ics`)
  * the intention of exiting the `Event` scope and re-entering the `Calendar` scope is never signaled (`MissingClosingTag.ics`, `MissingClosingTag2.ics`, `MissingClosingTag3.ics`)
  * the mandatory [DateTime](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#date-time) aren't present (`MissingCreationDate.ics`, `MissingStartDate.ics`)
* `INV_DT` is returned when the respective DateTime values exist, but are malformed in some way. This occurs when
  * the DateTime value doesn't follow [FORM #1 or FORM #2](https://tools.ietf.org/html/rfc5545#section-3.3.5) as per RFC 5545 standards (`InvalidStartDate.ics`, `InvalidCreationDate.ics`)
  * the DateTime content line exists, but its property value doesn't (`MalformedCreationDate.ics`, `MalformedStartDate.ics`)
* `INV_ALARM` is returned when there is an inconsistency in the `Alarm` scope. This occurs when
  * the mandatory [trigger](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#trigger) content line is missing (`MissingTrigger.ics`)
  * the mandatory trigger content line exists, but its property value doesn't (`NullTrigger.ics`)
  * the mandatory [action](https://github.com/jnguyen1098/iCalendarStresser/wiki/Glossary#action) content line is missing (`MissingAction.ics`)
  * the mandatory action content line exists, but its property value doesn't (`NullAction.ics`)
  * the intention of exiting the `Alarm` scope and re-entering the `Event` scope is never signaled (`MissingClosingTag.ics`, `MissingClosingTag2.ics`)
* `WRITE_ERROR` occurs when there is an error in writing the `Calendar` file to disk. This only occurs in `writeCalendar()`, so it is not tested in the `A1harness`.
* `OTHER_ERROR` occurs as a catch-all for everything else. This cannot be tested as it is developer-dependent. One of the most common uses for it is for when `malloc()` fails, but that is outside the scope of this project.