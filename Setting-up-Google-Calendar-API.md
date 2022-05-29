The setup of the Google Calendars API is a bit more complicated than the Notion Integration setup, but it requires just a few more steps.

### Setup

1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and create a new Project
2. Now switch to the newly created Project *(Can be done through the notifications panel by clicking `Select project` → see [screenshot](#adding-project))*
3. Open the sidebar and select `APIs & Services`, then go into the `Enabled APIs & services` menu item
4. Click `Enable APIs and services` at the top, search for `calendar` and add the `Google Calendar API` to your project *(see [screenshot](#google-calendar-api-search-result))*
5. Open the sidebar and go into the `OAuth consent screen` menu item
> **Setting up OAuth2**
> 1. Select `External` on `User type`
> 2. Fill out the required information *(name, email, dev contact)*
> 3. Click `Add or remove scopes` *(see screenshot [below](#oauth2-scope-selection))*
> - Here search for `calendar` and select `Google Calendar API`
> - Now select `../auth/calendar.readonly` and `../auth/calendar.events` under the scopes
> - Click `Update` to add the scopes to your OAuth2 screen
> 4. Under test users enter your account email
>
> Your OAuth2 screen is now set up
6. Open the sidebar and go into the `Credentials` menu item
7. Click `Create credentials` and create an `OAuth client ID`
8. Select an App type of `Web application` and fill in the required information
9. Add `https://developers.google.com/oauthplayground` as an authorized redirect URI
10. Now past your Cliend ID and Secret into your `.env` file
11. Go to the [OAuth 2 Playground](https://developers.google.com/oauthplayground/) and click the cog icon
12. Select `Use your own OAuth credentials` and paste in your client ID and secret *(see [screenshot](#oauth2-playground-settings))*
13. In the sidebar of the website scroll down until you find `Google Calendar API v3` and expand it
14. Select the scopes `https://www.googleapis.com/auth/clanedar.readonly` and `https://www.googleapis.com/auth/clanedar.events` and click `Authorize APIs` *(see [screenshot](#oauth2-playground-scopes))*
15. Fulfill the OAuth for your account
16. Click `Exchange authorization code for tokens` and copy your refresh token to your `.env` file *(see [screenschot](#oauth2-playground-tokens-result))*

DONE!

---

### Screenshots

#### Adding project

![add project](https://drive.google.com/uc?export=view&id=13JcHfxfQjYAUBR-m5GRkmd0HTp6YjTiz)

#### Notiofication panel after project creation

![notifications](https://drive.google.com/uc?export=view&id=13L7rjZUZDbbxqWiYJW240ffwRCy5CnCn)

#### Google Calendar API search result

![search result](https://drive.google.com/uc?export=view&id=13V_SRtvEguUXT_JCLUMYzBIyeLVU5g9p)

#### OAuth2 scope selection

![scopes](https://drive.google.com/uc?export=view&id=13ng_-E-ixa_lY9NPVTSXpBslyRXw6Z75)

#### OAuth2 Playground settings

![settings](https://drive.google.com/uc?export=view&id=13r1szaEkpO7fMQmZN2yGNMhz0sOFOqF-)

#### OAuth2 Playground scopes

![playground scopes](https://drive.google.com/uc?export=view&id=13rrD0Qe-BLvNgQOlslssreOTII_2pGmG)

#### OAuth2 Playground tokens result

![tokens result](https://drive.google.com/uc?export=view&id=140lL1loVH-GV1mFeCTDH6Q8cq5De_3sC)