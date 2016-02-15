### Policies

Policies kontrollieren den Zugriff auf Funktionen der Controller.
Falls in der `BetterMeetingsWithReact/config/policies.js` konfiguriert, wird vor dem Aufruf einer Methode geprüft ob diese ausgeführt werden darf

Eine genauere Dokumentation ist [hier](http://sailsjs.org/documentation/concepts/policies) zu finden.

### User Authentication

Mit den Policies werden zurzeit der MeetingController und der MeetingseriesController abgesichert.

So erlauben wir nur angemeldeten Nutzern (Gast oder Admin) bei einem Meeting teilzunehmen.
Und nur Admins dürfen auf die Inhalte einer Meetingseries zugreifen.

<br>

Ein Beispiel für die Absicherung des MeetingControllers in der policies.js ist  
    
    MeetingController: {  
      start: 'isAdmin',  
      end: 'isAdmin',  
      createAttendee: 'isAdmin',  
      get: 'isLoggedIn',  
      update: 'isLoggedIn'  
    },

Wobei 'isAdmin' und 'isLoggedIn' jeweils eine policy, und start, end, etc Methoden des Mettingcontrollers sind.