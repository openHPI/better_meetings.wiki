##EmailService

* zum Generieren der Einladungsemail an alle hinterlegten MeetingSeries-members
* zum Generieren der Zusammenfassungs-Email am Ende jedes beendeten Meetings an alle Telnehmer (attendees) mit angegebener Email
* Wichtig: Die richtige from-Email Adresse im Emailservice setzen
* Wichtig: unter node_modules/sails-hook-email/index.js muss der Emaildienst ebenfalls eingetragen sein, z.B.
```javascript
defaults: {
      __configKey__: {
        service: 'Mailgun',
        auth: {
          user: 'postmaster@youremail.mailgun.org',
          pass: 'yourpassword'
        },
        templateDir: path.resolve(sails.config.appPath, 'views/emailTemplates'),
        from: 'postmaster@youremail.mailgun.org',
        testMode: false
      }
    },
```

##MarkdownService
* parst Markdown Strings zu html Strings (für Emails)

##PersonService
* zum automatischen Erstellen einer Person und Hinzufügen zum jeweiligen Meeting

##QrCodeService
* stellt einen QrCode für ein Meeting bereit, um Gästen ein effizientes Teilnehmen an Meetings zu ermöglichen

##UrlService
* zum Erstellen eines Links für ein Meeting
* (geplant) zum Erstellen eines globalen Links für alle Meetings einer MeetingSeries