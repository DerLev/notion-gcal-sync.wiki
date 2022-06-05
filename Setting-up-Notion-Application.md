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

![capabilities](https://am3pap006files.storage.live.com/y4mOJOzP-PAgF7WCObJ3BIcQWPQRZggApMb2-drCzqOBb6nPbn9n3xyj9gLQQW3EoCGH1jZBAGzwKHdTqprK25CbMuxWHMZC_LG6jQVyILEJdrUanRdiHUOIFE3qGDNfx9E8QoJTjSZdrdD-J0SqJIexCcFVDKOzwfKOHkue-eTlM5q_ohuNfmoligFvMvvA661?width=908&height=510&cropmode=none)

#### Adding your Integration

Click on `Share` and on invite to add your integration to this page/database

![share](https://am3pap006files.storage.live.com/y4msMDznOG2e_vjJO-IXEyDpNISG3gTflMeWzIapWTXoEw30MZfuF_FGMy8hEiMmkSpBtsfgrWwMI6iDvWp9osZ51ka6HsXOqNu1H30zLyLi5Xe72bIGzqNZ4gESLVw2h44g1dKe6b6b68gJJuB6wiYkAthegaU-m-f29qWXNazxkOX15UrdYcaAEryBlC4MCac?width=840&height=270&cropmode=none)

![invite](https://am3pap006files.storage.live.com/y4mW_N_-hj24Qtu6nWFPnyXtlgzD6fQW2ssRdW9aEqnMQvsNIM9jtPyI38iBLMcPEUUrbxV8ArvirczEkZk-Yf4Hs_sP_fdY8CUROdQrpp2E07YgaiKNQQ_9FAoCHj-VaeL0MHTwZECoeDcwVO_X2A_o6EKIo6Fok5xdP7FeL0-QkDDwHS2yyIlmDpiKskxykRg?width=889&height=1024&cropmode=none)