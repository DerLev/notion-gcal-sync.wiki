The setup of the Google Calendars API is a bit more complicated than the Notion Integration setup, but it requires just a few more steps.

### Setup

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and create a new Project
2. Now switch to the newly created Project *(Can be done through the notifications panel by clicking `Select project` → see [screenshot](#adding-project))*
3. Open the sidebar and select `APIs & Services`, then go into the `Enabled APIs & services` menu item
4. Click `Enable APIs and services` at the top, search for `calendar` and add the `Google Calendar API` to your project *(see [screenshot](#google-calendar-api-search-result))*
5. Open the sidebar and go into the `OAuth consent screen` menu item
   1. Select `External` on `User type`
   2. Fill out the required information *(name, email, dev contact)*
   3. Click `Add or remove scopes` *(see screenshot [below](#oauth2-scope-selection))*
      - Here search for `calendar` and select `Google Calendar API`
      - Now select `../auth/calendar.readonly` and `../auth/calendar.events` under the scopes
      - Click `Update` to add the scopes to your OAuth2 screen
   4. Under test users enter your account email
6. Open the sidebar and go into the `Credentials` menu item
   1. Click `Create credentials` and create an `OAuth client ID`
   2. Select an App type of `Web application` and fill in the required information
   3. Add `https://developers.google.com/oauthplayground` as an authorized redirect URI
   4. Now past your Cliend ID and Secret into your `.env` file
7. Go to the [OAuth 2 Playground](https://developers.google.com/oauthplayground/) and click the cog icon
   1. Select `Use your own OAuth credentials` and paste in your client ID and secret *(see [screenshot](#oauth2-playground-settings))*
   2. In the sidebar of the website scroll down until you find `Google Calendar API v3` and expand it
   3. Select the scopes `https://www.googleapis.com/auth/clanedar.readonly` and `https://www.googleapis.com/auth/clanedar.events` and click `Authorize APIs` *(see [screenshot](#oauth2-playground-scopes))*
   4. Fulfill the OAuth for your account
   5. Click `Exchange authorization code for tokens` and copy your refresh token to your `.env` file *(see [screenschot](#oauth2-playground-tokens-result))*

   DONE!

---

### Screenshots

#### Adding project

![add project](https://am3pap006files.storage.live.com/y4mET4YB1zmGJCegOJiLl1ZCPCCE61VV9vREdDoNUEzcO9sMPoXq--UrDmuFUNrzSRmjlzqVj_vmXzVA_UW_liKBHlPvZxM33FKW2t0tYXmVF9AgDrlpnSq_qGdLlyMn4kXU-hHg6n1hxutqVvTLP8zEhBHIJ42QtF2LNYSe4fQo6vuUahi0rggiVyIogeOnBlt?width=1024&height=747&cropmode=none)

#### Notiofication panel after project creation

![notifications](https://am3pap006files.storage.live.com/y4mGdd1QCCWmSlcbJ3QHNnpPbCr7wHkxsML3Hb5UjjDTdPPCcfjcKQmjFVcUq2Nmh2EsOHy4UTaJkuC6egizsu46H1kNio5AwzKRyJQCIxR5psnyiOuBri9dxVCS-notQwhaXYit2BKP1KjYMaQPfjvD18wzDMQBqlRy9jWliZq_yO5pdT_WhogccvfuXSwPHRV?width=771&height=1024&cropmode=none)

#### Google Calendar API search result

![search result](https://am3pap006files.storage.live.com/y4mx-UCSVL9F97gh8vwoX-9Zx3M2xd4nIbnJTdJYhDq1A7RH3hPzIZ_EEh4WZOLHGGr01P5oNf7Yx6XEDHryrr2HKJXn4RmtmUK0la6srnwm8nfnQ_fNyeXbrxv-LfPukKw3S-dG7EnxX6IyV4MqUwX1WN69xAsWOatxP-n7GpjTUtKI-6UFQt-sWkMYpEFsXRl?width=1024&height=151&cropmode=none)

#### OAuth2 scope selection

![scopes](https://am3pap006files.storage.live.com/y4mUZZVXNPVfvSuJ2xbcSNzx_ulgrdnHMPVGDfOZlP3QtAGmeUS8aCdCXR3P3Q1xS8YdH0I4NUZ2psnJETxJxdiSfs1Fv__k4xeW2LhKRiK3Yrv3M_1a_3YRerZcPwfIqwu-iUH1R73qCSOTPFaApokhiOeJcaSgmEFr4m-j6YtBVG67enGW0nav-nMcnYZVe8G?width=836&height=1024&cropmode=none)

#### OAuth2 Playground settings

![settings](https://am3pap006files.storage.live.com/y4mSreOe6JPnw-ziyrmDOD4OlExUSenJ20vw_5PV9iFFhyoWf4t6PaHTnkneUfE1Qw6rdimWZ6tfgvhY1sI15H4vyjH7JRIV_eqh94pfJ06HgC4cqp0eqjIqPr1A7bN31R-5UX6mdgy2fbc3wr7PoycitGf5BEsjswebx3jPGU7Cfw-Cvzic0zNxJ43M_e6EWsq?width=833&height=1024&cropmode=none)

#### OAuth2 Playground scopes

![playground scopes](https://am3pap006files.storage.live.com/y4m8fJAaLdrHP7LznYAYxsDbN485CrvfxxwHOL9W4mmt7hSx7GOBSVCZog_oRQs8f-w6SHnOInqaeUFF5inDFO3ff7wIQXfjPhcjQ8UV7pqj0ZwjsGKQQOUL-aopsuWvtpw-Objqia669asWEp7arwBv151-PdcGfDxuUjJf3PL70RQFZvecOABH4ev3onkdEfV?width=908&height=354&cropmode=none)

#### OAuth2 Playground tokens result

![tokens result](https://am3pap006files.storage.live.com/y4mG94poBn9jMdUL3jDheXxpQr5aVpLDWiEaI9bDNlgsB7gaBH-HRo4wUsfu9GTs42i_oqkltToJ0Wg7FFZIihGkaSW21SJyVJoqecszZszKk_rMCLGPHgVVWpITr2mDmBSPuRxylCpBoOz6tlOs99IZtXsWfcCJYiLaZfySi_OFtova12LPLY9m9k52J3daOTC?width=980&height=672&cropmode=none)