Setting up the Notion Application is pretty straight forward.

### Setup

1. Go to the [Notion Developer Dashboard](https://www.notion.so/my-integrations) and create an application
2. Fill out the required fields of the form *(required capabilities [below](#required-capabilities))*
   > **Important**<br />
   > A Notion Application can only bind to one workspace.<br />
   > You cannot change the workspace afterwards!<br />
   > Select the workspace you want to use `notion-gcal-sync` on on this screen
3. Now you can retrieve your token and paste it into your `.env` file
4. Add your Notion Integration to your database(s) *(see [screenshot](#adding-your-integration))*

   DONE!

### Copying the database id

1. Go to databse and copy the link using the three dot menu
2. From the link extract the id *(below)*

   DONE!

#### Extract the id

Example link: https://www.notion.so/derlev/9f2b23bd9bac4151a86ba89a86fade8a?v=30ff4ab2347343f5a60d25d53b22c278
```
https://www.notion.so/derlev/9f2b23bd9bac4151a86ba89a86fade8a?v=30ff4ab2347343f5a60d25d53b22c278
                     |      |  ⤷ this is the db id          |
                     |      |
                     | ⤷ this part only exists when you have a custom subdomain set for your workspace
```
ID: `9f2b23bd9bac4151a86ba89a86fade8a`

---

### Screenshots

#### Required Capabilities

- Read Content
- Update Content
- Insert Content

![capabilities](https://drive.google.com/uc?export=view&id=133o2U9XnulI7cIEDQ_bYxPV8eAufdstG)

#### Adding your Integration

Click on `Share` and on invite to add your integration to this page/database

![share](https://drive.google.com/uc?export=view&id=134gIqbQMfMDMrvHRC3Q7TM3nqdEe2hTJ)

![invite](https://drive.google.com/uc?export=view&id=13EZ573QZASWQrQr-T-VXelyWLefadnWx)