##Allgemein

Die Sails Dokumentation für [Controller](http://sailsjs.org/#!/documentation/concepts/Controllers) und [Models](http://sailsjs.org/#!documentation/models) ist sehr zu empfehlen.

Die Controller und Models liegen unter:
`BetterMeetingsWithReact/api/controllers/` und 
`BetterMeetingsWithReact/api/models/` .

In ihrer Umsetzung folgen sie dem folgenden Klassendiagramm:

![Klassendiagramm Better Meetings](https://raw.githubusercontent.com/openHPI/better_meetings/master/misc/klassendiagramm.png)

##Person

`identity: 'person'`

Das Model Person repräsentiert alle möglichen Nutzer des Systems in der Datenbank, also Admins, reguläre Nutzer (Nutzername, Passwort, Emailadresse), Gäste (Nutzername, Emailadresse) und einmalige Gäste.
Reguläre Nutzer werden zu einer MeetingSeries eingeladen. Eine Person kann zugewiesene ToDoItems und erstellte ToDoItems besitzen.

##MeetingSeries

`identity: 'meetingseries'`

Das Model MeetingSeries repräsentiert eine Art Meta-Veranstaltung, deren einzelne Instanzen die einzelnen realen Meetings sind. Die MeetingSeries dienen dazu, gemeinsame Daten für eine Serie aus Einzelveranstaltungen vorzuhalten. So können zum Beispiel AgendaItems mit ihren zugehörigen ToDoItems aus dem vorherigen Meeting, die nicht abgehakt worden sind, in die nächste Instanz der Serie übergeben werden. 

##Meeting 

`identity: 'meeting'`

Das Model Meeting repräsentiert eine einzelne Instanziierung aus einer Meetingserie. Ein Meeting muss sogar zu einer MeetingSeries gehören. Es speichert Teilnehmer, Tagesordnungspunkte (AgendaItems) und sonstige Einzelheiten.
Zudem besitzt jedes Meeting einen eindeutigen Link, der beim Erstellen des Meetings durch den Admin generiert und an alle hinterlegten Teilnehmer gesendet werden soll.

##AgendaItem

`identity: 'agendaitem'`

Ein Agendaitem repräsentiert einzelne Tagesordnungspunkte, die einem Meeting angehängt werden. Dieses kann eine Beschreibung, untergeordnete Tagesordnungspunkte (subAgendaItems) und eine Liste an Todos (ToDoItems) besitzen.

##ToDoItem

`identity: 'todoitem'`

Das ToDoItem repräsentiert ein einzelnes Todo. Es ist einem AgendaItem zugewiesen und kann eine Beschreibung, einen Autor, eine zugewiesene Person und andere Kleinigkeiten besitzen.

##Assoziationen zwischen den Models

Mehr dazu auf der Seite [Datenbank](https://github.com/openHPI/better_meetings/wiki/Datenbank)