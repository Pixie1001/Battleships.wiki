I ran through the codebase and made a note of the quality and frequency of the documentation used. On the most part, it was of quite a high and consistent quality, with each class and major method having detailed descriptions. Although some methods are missing such documentation, I’ve found them for the most part to be fairly simple with self-explanatory names like ‘PlayMissSequence’ that would render any further documentation redundant.

However, the documentation certainly does have holes. For example, the ShowMessage method in GameResources.vb has several lines of commented out code, which programmers might find confusing.

Some enumerators are also less well documented than others. For example, ShipName.vb includes a spelling error and fails to elaborate on what the number associated with each ship means.

However, despite these minor issues, I would recommend waiting until all known bugs, which were previously catalogued by line number, are fixed before altering any comments so as to not make the task any more difficult by altering the total lines in any given file.

In the event that any new classes are added to the project I the future, I would recommend that they also have a comprehensive description, as well as individual lines of documentation above each method – with possible additional lines added within the codeblock for particularly long, abstract or complex attributes and methods.