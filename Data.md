The DiMe data model is represented by the `DiMeData` class and its
subclasses in the Java source code. These can be found in the source
directory: [`src/main/java/fi/hiit/dime/data`][dime-data]. You can
also see the class hierarchy from the [javadoc page][javadoc]
(requires a HIIT username that is member of the reknow group).

DiMe is centered around loggers inputting events, represented by the
`Event` class and its subclasses. For example an event could be:

- *the user has looked at a PDF document*
- *the user's pulse is so-and-so*

Some events contain linked objects, such as the document that was
looked at. These objects, which can appear in several events, e.g.
when the user closes the same document are represented by the
`InformationElement` class and its subclasses.

If you need a new data class, it should be implemented as subclass of
the existing ones - please discuss it first e.g. in

- the [#dime channel on Slack](https://reknow.slack.com/messages/dime/), or
- open an issue in the [issue tracker][issues], or
- send an email to <mats.sjoberg@helsinki.fi>.

[issues]: https://github.com/HIIT/dime-server/issues
[dime-data]: https://github.com/HIIT/dime-server/tree/master/src/main/java/fi/hiit/dime/data
[javadoc]: http://www.hiit.fi/g/reknow/javadoc/dime-server/fi/hiit/dime/data/package-tree.html
