##Views

Im Projekt verwenden wir das CSS-JS-Frontend-Framework [Bootstrap](http://getbootstrap.com). Dazu verwenden wir das kommerzielle Bootstrap Theme [Nifty](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj0kPPL5fXKAhXiDZoKHU6yAvEQFggfMAA&url=https%3A%2F%2Fwrapbootstrap.com%2Ftheme%2Fnifty-responsive-admin-template-WB0048JF7&usg=AFQjCNGl6OZSK2WpXjJkuTg_5iHrikyz6w&sig2=rTOZypZ6sFzeL_vfkrqxtw&bvm=bv.114195076,d.bGs).

Für die Stylesheets verwenden wir den CSS-Preprozessor [less](http://lesscss.org/).

Folgende Views wurden realisiert
+ `dashboard.ejs` dient dem angemeldeten User als Übersicht für eigene Meetingserien und alle anstehenden Meetings
+ `meeting.ejs` implementiert die Kernfunktion der Applikation
+ `meetingserien.ejs` stellt den Überblick über eine Meetingseries dar. In diesem View kann die Meetingseries angepasst und neue Meetings erstellt werden.
+ `todos.ejs` liefert eine Übersicht über alle Aufgaben, die einem User in den Meetings zugeteilt wurden.

##React

In diesem Projekt verwenden wir die JS-Library [React](https://facebook.github.io/react/) auf Grundlage der [Fluxarchitektur](https://facebook.github.io/flux/docs/overview.html).
Die React-Komponenten befinden sich in `BetterMeetingsWithReact/assets/app/components/`

Die Komponentenarchitektur sieht wie folgt aus:
![Komponentenarchitektur Better Meetings](https://raw.githubusercontent.com/openHPI/better_meetings/master/misc/componentstructure.png)

Die Komponenten der FluxMeetingApp werden in dem View `BetterMeetingsWithReact/views/meeting.ejs` eingebunden und sind über die Route `/meeting/id/"eigeneURL"` erreichbar.


