Here are all the config files with explanaitions if needed.<br />
You can just copy and paste them into your folder and configure the container.

---

### `.env`

```
GOOGLE_CID = Google OAuth2 Client ID
GOOGLE_CS = Google OAuth2 Client Secret
GOOGLE_ACCOUNT_REFRESH_TOKEN = Google OAuth2 Refresh Token for your account
TZ = Timezone (e.g. Europe/Berlin)
NOTION_TOKEN = Notion Integration Secret
SYNC_INTERVAL = Sync interval in minutes
```

---

### `dbs.js`

```javascript
const dbs = {
  // start db schema
  'notion db id': {
    title: 'Title field name from notion',
    description: 'Description field name from notion',
    date: 'Date field name from notion',
    location: 'Location field name from notion',
    meetingURL: 'Meeting URL field name from notion',
    lastEdited: 'Last edited field name from Notion',
    gcalID: 'GCal ID field name from Notion',
    eventEnded: 'Event ended field name from Notion',
    additional: {}
  },
  // end db schema
  // add more dbs here if you need | follow the same schema as above
}

export default dbs
```

#### Fields

| Field         | Explaination                                                        |   Property type  | Nullable |
|---------------|---------------------------------------------------------------------|:----------------:|:--------:|
| `title`       | This is the title of the event                                      | title            |          |
| `description` | The event's description *(currently not formatted correctly)*       | text             | ✅        |
| `date`        | The start and end date of an event                                  | date             |          |
| `location`    | The location of the event                                           | text             | ✅        |
| `meetingURL`  | The URL of the Google Meet conference assigned to the event         | url              | ✅        |
| `lastEdited`  | The last edited time field from Notion                              | last edited time | ✅        |
| `gcalID`      | The field where Google Calendar IDs are stored                      | text             | ✅        |
| `eventEnded`  | This field will get checked if the event lies in the past           | checkbox         | ✅        |
| `additional`  | Additional fields for this database<br>see [Custom Properties](https://github.com/DerLev/notion-gcal-sync/wiki/Custom-Properties) | any              |          |

If a field is `nullable` this means that it's not required and can be disabled by replacing the string with `null`<br />
*Example: disabling the meeting url*
```javascript
const dbs = {
  // start db schema
  'notion db id': {
    title: 'Title field name from notion',
    description: 'Description field name from notion',
    date: 'Date field name from notion',
    location: 'Location field name from notion',
    meetingURL: null,
    lastEdited: 'Last edited',
    gcalID: 'GCal ID',
    eventEnded: 'Done',
    additional: {}
  },
}

export default dbs
```

---

### `gcal-sync.js`

```javascript
const gcals = [
  // start gcal schema
  {
    id: 'gcal id',
    notionDB: 'notion db id',
    additional: {} // <-- add aditional fields for this GCal | see https://developers.notion.com/reference/property-value-object
  },
  // end gcal schema
  // add more gcals here if you need | follow the same schema as above
]

export default gcals
```