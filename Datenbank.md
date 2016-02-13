###ORM

SailsJS kommt ab Werk mit einer Datenbankabstraktion [Waterline ORM](https://github.com/balderdashy/waterline), die es dem Entwickler ermöglicht, unabhängig der eingesetzten Datenbanktechnik, die Datenmodelle und Schemes in einer für alle Technik einheitlichen Sprache zur formulieren.

Für den Entwichklungsprozess haben wir uns für einen Disk-Speicher als Datenbank entschieden, um von möglichst vielen Orten aus lokal entwickeln zu können. Die entsprechenden Einstellungen dazu sind hier zu treffen:

`BetterMeetingsWithReact/config/models.js`

Die verwendete Datenbank kann jederzeit un auch in Abhängigkeit der Betriebsumgebung durch das Editieren weniger Parameter geändert werden.

###Assoziationen

Die [Syntax](http://sailsjs.org/documentation/concepts/models-and-orm/attributes) der Models ist äußerst intuitiv. Einzig das formulieren von 1:1-, 1:n- und n:n-Assoziationen ist etwas besonders und kann [hier](https://github.com/balderdashy/waterline-docs/blob/master/models/associations/associations.md) eingesehen werden.