##Allgemein

Das Routing befindet sich unter:    
`BetterMeetingsWithReact/config/routes.js`

+ [Link](http://sailsjs.org/documentation/concepts/routes) zu Routing Dokumentation
+ anders als in der offiziellen Dokumentation angebeben funktionieren die Blueprint-Routes nicht einwandfrei, obwohl die entsprechenden config-Einstellungen ([Blueprint API](http://sailsjs.org/documentation/reference/blueprint-api?q=blueprint-routes)) so gewählt wurden. Vermutlich handelt es sich hierbei um einen Bug.

##Echtzeitfeatures

Die Routen können in der o.g. `routes.js` entweder für die GET- oder für die POST-Http-Methode erstellt werden. Jedoch werden für die Echtzeitfunktionalität unbedingt POST-Routen benötigt.

__Beispiel:__  
`    'GET /meetingseries/view/:id': 'MeetingSeriesController.view',`  
`    'POST /meetingseries/delete': 'MeetingSeriesController.delete',`