##Allgemein

Die Controller und Models liegen unter:
`BetterMeetingsWithReact/api/controllers/` und 
`BetterMeetingsWithReact/api/models/` 

In ihrer Umsetzung folgen sie dem folgenden Klassendiagramm:

![Klassendiagramm Better Meetings](https://raw.githubusercontent.com/openHPI/better_meetings/master/misc/klassendiagramm.png)

##Person

`identity: 'person'`

Das Model Person repräsentiert alle möglichen Nutzer des Systems in der Datenbank.

##MeetingSeries

`identity: 'meetingseries'`

Das Model Meetingseries repräsentiert eine Art Meta-Veranstaltung, deren einzelne Instanzen die einzelnen realen Meetings sind. Die Meetingseries dienen dazu gemeinsame Daten für eine Serie au Einzelveranstaltungen vorzuhalten. So können zum Beispiel Todos aus dem vorherigen Meeting, die nicht abgehakt worden sind, in die nächste Instanz der Serie übergeben werden. 

##Meeting 

`identity: 'meeting'`

Das Model Meeting repräsentiert eine einzelne Instazierung aus einer Meetingserie, ein Meeting muss sogar zu eioner Meetingserie gehören. Es speichert Teilnehmer, Tagesordnungspunkte, Todos und sonstige Einzelheiten.

##AgendaItem

`identity: 'agendaitem'`

Agendaitem-Model repräsentier einzelne Tagesordnungspunkte, die einem Meeting angehängt werden.

##ToDoItem

`identity: 'todoitem'`

Das Todoitem-Model fasst alle einzelnen Todos.

##Assoziationen zwischen den Models

Mehr dazu auf der Seite [Datenbank](https://github.com/openHPI/better_meetings/wiki/Datenbank)