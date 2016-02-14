##Views

Im Projekt verwenden wir das CSS-JS-Frontend-Framework [Bootstrap](http://getbootstrap.com). Dazu verwenden wir das kommerzielle Bootstrap Theme [Nifty](https://www.google.de/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwj0kPPL5fXKAhXiDZoKHU6yAvEQFggfMAA&url=https%3A%2F%2Fwrapbootstrap.com%2Ftheme%2Fnifty-responsive-admin-template-WB0048JF7&usg=AFQjCNGl6OZSK2WpXjJkuTg_5iHrikyz6w&sig2=rTOZypZ6sFzeL_vfkrqxtw&bvm=bv.114195076,d.bGs).

Für die Stylesheets verwenden wir den CSS-Preprozessor [less](http://lesscss.org/).
 
##React

In diesem Projekt verwenden wir die JS-Library [React](https://facebook.github.io/react/) auf Grundlage der [Fluxarchitektur](https://facebook.github.io/flux/docs/overview.html).
Die React-Komponenten befinden sich in `BetterMeetingsWithReact/assets/app/components/`

Die Komponentenarchitektur sieht wie folgt aus:
![Komponentenarchitektur Better Meetings](https://raw.githubusercontent.com/openHPI/better_meetings/master/misc/componentstructure.png)

Die Komponenten FluxAdminApp und FluxMeetingApp sind in den Views `BetterMeetingsWithReact/views/amdin.ejs` und `BetterMeetingsWithReact/views/meeting.ejs` eingebunden und sind über die Routes `/admin` bzw. `/meeting` erreichbar.


