To configure the app, you'll first need to create the [config files]() and fill them with the dummy config.
Then you can follow these steps

1. put all your tokens into your [`.env`](https://github.com/DerLev/notion-gcal-sync/wiki/Configuration-files#env) file
   - you'll also need to set a timezone *(e.g. `Europe/Berlin` | [TZ database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List))* and a sync interval *(min: 1 | max: 1439)* here
2. get your Notion database id(s) *([read here](https://github.com/DerLev/notion-gcal-sync/wiki/Setting-up-Notion-Application#copying-the-database-id))*
3. fillout your [`dbs.js`](https://github.com/DerLev/notion-gcal-sync/wiki/Configuration-files#dbsjs) file with your database id(s) according to the schema
   > more info on the fields config below
4. execute the command below in a terminal and replace the environment variables with your tokens

   **shell**
   ```bash
   docker run \
   -e GOOGLE_CID=OAUTH2_CLIENT_ID \
   -e GOOGLE_CS=OAUTH2_CLIENT_SECRET \
   -e GOOGLE_ACCOUNT_REFRESH_TOKEN=REFRESH_TOKEN_FOR_YOUR_ACCOUNT \
   ghcr.io/derlev/notion-gcal-sync:v1 yarn listCals
   ```

   **PowerShell**
   ```powershell
   docker run `
   -e GOOGLE_CID=OAUTH2_CLIENT_ID `
   -e GOOGLE_CS=OAUTH2_CLIENT_SECRET `
   -e GOOGLE_ACCOUNT_REFRESH_TOKEN=REFRESH_TOKEN_FOR_YOUR_ACCOUNT `
   ghcr.io/derlev/notion-gcal-sync:v1 yarn listCals
   ```
5. now you can configure your [`gcal-sync.js`](https://github.com/DerLev/notion-gcal-sync/wiki/Configuration-files#gcal-syncjs) with the calendar ids output by the command above

   DONE!

---

### `dbs.js` fields

In the `dbs.js` file there are required fields and optional ones.<br />
Most of the configuration options require you to put the name of the property in.

<ins>**Example**</ins>
```javascript
title: 'Title'
```

![example screenshot](https://am3pap006files.storage.live.com/y4mu2QbKHdXlX7CP_w1mMxYIHKGWbxlE5SxiDYPaJ7QGddr1t980r1SrsCixiPasHx_5uZA-varyhefLUQprFmG7Ow3nS0k-3X_Ej6NNzgliquXilgIBqQ2L0ZnDWtxQYBvM-upKrDQUCsP0rCIrRDEXPcwH8NV4gy2XG1UNX7mOCBlKa_M1vEKfmC9qSFNp7ei?width=332&height=142&cropmode=none)

#### Required

| Field        | Explanation                                                                                | Property type |
|--------------|--------------------------------------------------------------------------------------------|:-------------:|
| `title`      | The title of the event                                                                     | title         |
| `date`       | The start and end time of the event                                                        | date          |
| `additional` | See [custom properties](https://github.com/DerLev/notion-gcal-sync/wiki/Custom-Properties) | any           |

#### Optional

Optional fields can be disabled by replacing the value with `null`.

<ins>**Example**</ins>
```javascript
// enabled
location: 'Location'

// disabled
location: null
```

| Field         | Explanation                                                                     |   Property type  |
|---------------|---------------------------------------------------------------------------------|:----------------:|
| `description` | The event's description *(currently not correctly formatted)*                   | text             |
| `location`    | The location the event takes place                                              | text             |
| `meetingUrl`  | The url of the attached Google Meet meeting *(cannot be edited through Notion)* | url              |
| `gcalID`      | The id of the Google Calendars event                                            | text             |
| `eventEnded`  | Whether the event has ended                                                     | checkbox         |

> **IMPORTANT**
> 1. If your calendar has recurring events which occur in the timespan of under a year it is highly recommended to use the `gcalID` field
> 2. If you want to sync the calendar both ways you'll als need to configure the `gcalID` field