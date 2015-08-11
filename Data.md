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

# Example

Below is an example of a `DesktopEvent` with its corresponding
`Document`. This example represents a user having accessed a web page,
i.e. the document is the web page in this case, and the event
specifies when the web page was accessed.

The example is given below in JSON, which is the data format used for
uploading to and downloading from DiMe. The fields and their meaning
are explained below in the comments.

```javascript
{
    "@type": "DesktopEvent", // this corresponds to the Java event class
    "actor": "Firefox", // the program that produced the event, here the web browser
    "id": "f9654c54d7f38acfe179b04de8c0554ea1d6481b", // a unique id, if left empty DiMe will generate a random id
    "origin": "hp8x-15.cs.helsinki.fi", // typically the host name of the computer where the event was generated
    "start": "2015-08-11T12:56:53Z", // time stamp when the event was started
    "type": "http://www.semanticdesktop.org/ontologies/2010/01/25/nuao#UsageEvent" // type using the Semantic Desktop ontology
    "targettedResource": {  // the contained InformationElement
        "@type": "Document", // the Java class
        "id": "d74fa5afb9c04e148fc75a640348f8648c17812b",  // a unique id, if left empty DiMe will generate a random id
        "isStoredAs": "http://www.semanticdesktop.org/ontologies/2007/03/22/nfo#RemoteDataObject",
        "mimeType": "text/html", // mime type, optional
        "plainTextContent": "The revolution has begun...", // the plain text, used for search
        "title": "Revolution of Knowledge Work | Revolution of Knowledge Work", // title of the document
        "type": "http://www.semanticdesktop.org/ontologies/2007/03/22/nfo#Document", // type using the Semantic Desktop ontology
        "uri": "http://www.reknow.fi/" // the URI of the web page or document
    },
}
```

# Adding data classes

If you need a new data class, it should be implemented as subclass of
the existing ones - please discuss it first e.g. in

- the [#dime channel on Slack](https://reknow.slack.com/messages/dime/), or
- open an issue in the [issue tracker][issues], or
- send an email to <mats.sjoberg@helsinki.fi>.

[issues]: https://github.com/HIIT/dime-server/issues
[dime-data]: https://github.com/HIIT/dime-server/tree/master/src/main/java/fi/hiit/dime/data
[javadoc]: http://www.hiit.fi/g/reknow/javadoc/dime-server/fi/hiit/dime/data/package-tree.html
